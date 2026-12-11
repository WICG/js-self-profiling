# JS Self-Profiling Markers

## Introduction

It is difficult to analyze a trace without visibility into the context around it and the events competing for the UI thread such as rendering or painting.
By adding markers to the captured samples, web developers will be able to correlate slow traces with the browser activity.

End-users will benefit from faster and more efficient websites by giving the tools to web-developers to understand how their application performs on conditions encountered on real user devices.

## Goals 

* Being able to identify the browser activity at the time the sample was captured
* Being able to differentiate scripting, rendering, painting and GC related activities.

## Context

### Javascript profilers

Javascript profilers offered by User Agents give detailed insights to the browser activity during the trace,  common categories include: scripting, rendering and painting. The level of details and the events themselves can vary per browser, see [Gecko](https://github.com/mozilla/gecko-dev/blob/master/devtools/client/performance/modules/markers.js#L12) and [v8](https://source.chromium.org/chromium/chromium/src/+/main:third_party/devtools-frontend/src/front_end/panels/timeline/TimelineUIUtils.ts;l=1252?q=TimelineUIUtils.ts&ss=chromium).

In addition to highlight browser activity around task execution, profilers also show events that may pause stack execution like [Garbage Collection](https://source.chromium.org/chromium/chromium/src/+/main:third_party/devtools-frontend/src/front_end/panels/timeline/TimelineUIUtils.ts;l=1339?q=TimelineUIUtils.ts&ss=chromium). This type of browser activity is not detectable with stacks alone and make trace analysis more difficult.

### Trace

Details about the Javascript Self-Profiling API trace format can be found [here](https://wicg.github.io/js-self-profiling/#the-profilertrace-dictionary).

Generally, a trace is represented as a collection of sample with a **timestamp** and **stack id** fields:

```
{
    "stacks" : [
        {"frameId" : 0},
        {"frameId" : 1,"parentId" : 0},
        {"frameId" : 2,"parentId" : 1}
    ], 
    "samples" : [
        {"timestamp" : 1551.73499998637,"stackId": 2},
        {"timestamp" : 1576.83999999426,"stackId": 1},
        {"timestamp" : 1601.90499993041}
    ],
}
```

## Format proposal


The proposal is to add a **marker** member to the sample dictionary:

* `marker`: optional string identifying the reported browser activity. If the member is absent, no activity classification was reported; this does not imply that the agent was idle.

The marker represents the type of work being executed by the User Agent. Since some work like GC may interrupt stack execution it is necessary to add a marker to a sample with a stack to differentiate script execution from any other type of work.
 
The marker can be one of the following strings:

* `script`: script related activity as specified in the [script processing model](https://html.spec.whatwg.org/#script-processing-model)
* `gc`: garbage collection related activity
    For trace analysis developers need to be able to identify frames that were not executing on the main thread due to a garbage collection.
    The W3C design principle [recommends](https://w3ctag.github.io/design-principles/#js-gc) not exposing the timing of a garbage collection and APIs depending on GC must set clear expectation about their interaction with the GC, see [WeakRef](https://tc39.es/ecma262/#sec-weak-ref-objects).
    The marker reports sampled activity, not an exact GC event or its duration. Sampling is best-effort and subject to user-agent limits; the API does not guarantee a fixed 10 ms resolution. The `gc` marker is exposed only in cross-origin isolated contexts, but this restriction does not resolve all timing-exposure concerns discussed below.
* `other`: all other activities that do not fit the other classification


Rendering stages are not fully specified in the event loop processing model, see [Update the rendering](https://html.spec.whatwg.org/#update-the-rendering).
But we can envision 3 markers corresponding to the stages described in draft document [resize-observer](https://www.w3.org/TR/resize-observer/#html-event-loop):
* `style`
* `layout`
* `paint`


```
enum ProfilerMarker { "script", "gc", "style", "layout", "paint", "other" };

dictionary ProfilerSample {
  required DOMHighResTimeStamp timestamp;
  unsigned long long stackId;
  ProfilerMarker? marker;
};
```

## Conditional Marker Exposure

Markers are conditionally exposed based on the security context to balance developer utility with privacy protection:

**Cross-Origin Isolated contexts** (as determined by the environment's cross-origin isolated capability):
- All marker types are available: `script`, `gc`, `style`, `layout`, `paint`, `other`

**Non-isolated contexts** (regular browsing contexts):
- Only `style` and `layout` markers are available
- The `gc`, `paint`, `script`, and `other` markers are filtered out for security reasons

This graduated approach allows developers to access layout and style timing information (already available through DOM APIs and CSSOM) in regular contexts, while requiring explicit Cross-Origin Isolation for more sensitive timing data.

For detailed technical specification, see the [Conditional Markers Exposure explainer](https://github.com/MicrosoftEdge/MSEdgeExplainers/blob/main/ConditionalMarkersExposure/explainer.md).

### Interpreting absent markers and compatibility

An implementation of the current specification follows the marker capture and filtering algorithms for each captured sample. The optional `marker` member accommodates omissions resulting from those algorithms; it does not make implementing marker processing optional.

A marker can be absent because no category applies, because the activity is attributable to a cross-origin document, or because the marker is suppressed by the exposure rules. For example, a non-isolated trace containing only script activity can legitimately have no markers. Cross-origin isolation permits the full marker vocabulary but does not guarantee that any particular marker will appear.

The base JS Self-Profiling API has also been deployed without the markers extension. An entirely unmarked trace therefore cannot, by itself, distinguish an implementation without marker support from an implementation that exposed no markers for the sampled activity. The presence of `Profiler` alone does not establish marker support. Consumers must not infer idle time or lack of browser activity from missing markers, including when every sample in a trace lacks a marker.

## Key scenarios

### Browser activity

In the current implementation a trace captured by a web application developer shows gaps between each stack that cannot be interpreted.
The addition of markers to samples helps developers understand what are the browser operations that made the trace slow outside of javascript and enables them to minimize style or layout impact for example. 

trace with markers:

```
  "samples" : [
    {
      "timestamp" : 100,
      "stackId": 2,
      "marker": "script"
    },
    {
      "timestamp" : 110,
      "stackId": 1,
      "marker": "script"
    },
    {
      "timestamp" :120,
    }
    {
      "timestamp" :130,
        "marker": "style"
    },
    ....
    {
        "timestamp" :150,
        "marker": "layout"
    },
    ....
    
    {
        "timestamp" :170,
        "marker": "paint",
        "stackId": 3
    },
    {
      "timestamp" : 180,
      "stackId": 3,
      "marker": "script"
    }
```

### Report layout thrashing.

Some properties or methods may trigger the browser to recompute the style or layout. 
Without a marker tagging a sample for a render operation, there is no easy way to differentiate script execution from a rendering operation.
This is especially useful considering that operations triggering a re-flow are UA dependent and are subject to change.

trace without markers:

```
  "samples" : [
    {
      "timestamp" : 100,
      "stackId": 2, // operation recomputing the layout
    },
    {
      "timestamp" : 110,
      "stackId": 2, 
    },
    {
      "timestamp" : 120,
      "stackId": 1,
    },
    {
      "timestamp" :130
    }
```

trace with markers:

```
  "samples" : [
    {
      "timestamp" : 100,
      "stackId": 2,
      "marker": "layout"
    },
    {
      "timestamp" : 110,
      "stackId": 2,
      "marker": "layout"
    },
    {
      "timestamp" : 120,
      "stackId": 1,
      "marker": "script"
    },
    {
      "timestamp" :130
    }
```

### Long trace due to GC activity

A sample was captured indicating 30 ms spent on stack 2. A major GC happened at timestamp 105 that took 20 ms to complete.
With the addition of markers, a web application developer will be able to attribute the longer duration to a GC event.
This can be used to dismiss longer samples due to random GC events or to focus on the memory allocation pattern of his application if this type of traces increases over time.

Trace without browser markers:

```
  "samples" : [
    {
      "timestamp" : 100,
      "stackId": 3
    },
    {
      "timestamp" : 110,
      "stackId": 2
    },
    {
      "timestamp" : 120,
      "stackId": 2
    },
    {
      "timestamp" : 130,
      "stackId": 2
    },
    {
      "timestamp" : 140,
      "stackId": 1
    },
    {
      "timestamp" : 150
    }
```

Trace with markers:

```
  "samples" : [
    {
      "timestamp" : 100,
      "stackId": 3,
      "marker": "script"
    },
    {
      "timestamp" : 110,
      "stackId": 2,
      "marker": "script"
    },
    {
      "timestamp" : 120,
      "stackId": 2,
      "marker": "gc"
    },
    {
      "timestamp" : 130,
      "stackId": 2,
      "marker": "gc"
    },
    {
      "timestamp" : 140,
      "stackId": 1,
      "marker": "script"
    },
    {
      "timestamp": 150
    }
```

### Conditional marker availability example

**In a Cross-Origin Isolated context** (all markers available):

```json
{
  "samples": [
    {
      "timestamp": 100,
      "stackId": 2,
      "marker": "script"
    },
    {
      "timestamp": 110,
      "marker": "gc"
    },
    {
      "timestamp": 120,
      "marker": "style"
    },
    {
      "timestamp": 130,
      "marker": "layout"
    },
    {
      "timestamp": 140,
      "marker": "paint"
    }
  ]
}
```

**In a regular (non-isolated) context** (only `style` and `layout` markers available):

```json
{
  "samples": [
    {
      "timestamp": 100,
      "stackId": 2
    },
    {
      "timestamp": 110
    },
    {
      "timestamp": 120,
      "marker": "style"
    },
    {
      "timestamp": 130,
      "marker": "layout"
    },
    {
      "timestamp": 140
    }
  ]
}
```

Note how `gc`, `script`, and `paint` markers are filtered out in non-isolated contexts for security reasons.

## Privacy and Security

Careful consideration must be taken to avoid leaking top level UA work performed on a cross-origin document. When work is attributable to a specific document, its marker is exposed only if that document is same-origin with the profiler. Work that is not attributable to a single document, such as engine-wide garbage collection, is instead restricted to cross-origin isolated contexts.

To balance developer utility with privacy protection, markers are conditionally exposed based on security context:

**Non-isolated markers** (`style`, `layout`): Exposed in both isolated and non-isolated contexts. Existing DOM APIs and CSSOM already allow observation of style and layout work; this motivates the narrower exposure, rather than establishing that the markers have no security risk.

**Isolation-restricted markers** (`gc`, `paint`, `script`, `other`): Only available in Cross-Origin Isolated contexts to mitigate potential timing attacks and cross-origin information leakage. These markers could potentially be used for side-channel attacks or to infer information about cross-origin content.

There is a risk to introduce a new source of side channel information through this API. The conditional exposure model mitigates this risk by:
- Requiring Cross-Origin Isolation for sensitive timing information
- Limiting non-isolated contexts to style and layout markers, motivated by existing ways to observe that work
- Applying the same-origin check to document-attributable work, while restricting work not attributable to a single document, such as engine-wide garbage collection, to cross-origin isolated contexts

Additional checks may also be required by user agents to implement this feature.

### Outstanding concerns about the base API

WebKit [raised concerns about the base JS Self-Profiling API in 2021](https://github.com/mozilla/standards-positions/issues/477#issuecomment-765106364). Our [subsequent response in the WebKit discussion](https://github.com/WebKit/standards-positions/issues/717#issuecomment-5431720558) acknowledges that these remain relevant:

* **Active profiling overhead:** Gathering stack samples and any effects on engine optimizations incur runtime costs. Opt-in limits which documents can profile; it does not eliminate the cost to users of those documents. The magnitude is engine-specific.
* **Memory use:** Capturing and retaining backtraces and trace data consumes memory. A sample-buffer limit does not eliminate those costs.
* **Cross-origin diagnostic limitations:** Restrictions on observing cross-origin execution protect that boundary but limit the API's usefulness for diagnosing work in cross-origin content, such as embedded advertisements.
* **Engine-specific timing exposure:** Profiling may reveal information about compilation or optimization behavior that is harder to infer through existing timing APIs. Marker isolation restrictions do not resolve this concern about the base API.

Lazy profiler initialization can defer startup work, but it does not remove active-session CPU or memory costs. The markers extension provides additional activity context; it does not resolve the concerns above. Continued engagement with other browser vendors is needed to evaluate them and possible mitigations.

## Considered alternatives

Instead of setting a marker at the sample level, it is possible to attach the marker to a stack element instead.
A single JS stack may be duplicated to represent the different markers that it’s been associated with during the sampling.
Browser activity not linked to a script may be represented by a top level entry with a marker field.

This approach has the disadvantage of making the stack resolution logic more complex and breaks the one to one mapping between the script’s stack and the trace’s stack.
For example the `parentId` attribution is no longer clearly defined. In case of a duplicate stack we have multiple candidates and defaulting to the stack marked `script` is not an option since that stack is not guaranteed to exist.

Using the same GC example the trace would be presented like this:

```
{
    "stacks" : [   
        {"marker" : "idle"}, // id: 0
        {"marker" : "script"}, 
        {"marker" : "parse"},
        {"marker" : "gc"},
        {"marker" : "paint"},
        {"marker" : "other"},
        {"frameId" : 1, "marker": "script"}, // id: 6
        {"frameId" : 2, "parentId" : 6, "marker": "script"}, // id: 7
        {"frameId" : 2, "parentId" : 6, "marker": "gc"}, // id: 8
        {"frameId" : 3, "parentId" : 8, "marker": "script"} // id: 9
    ], 
    "samples" : [
        {
            "timestamp" : 100,
            "stackId": 9,
        },
        {
            "timestamp" : 110,
            "stackId": 7,
        },
        {
            "timestamp" : 120,
            "stackId": 8,
        },
        {
            "timestamp" : 130,
            "stackId": 8,
        },
        {
            "timestamp" : 140,
            "stackId": 6,
        },
        {
            "timestamp" :150,
            "stackId": 0
        }
}
```

## Security and Privacy questionnaire

`01. What information might this feature expose to Web sites or other parties,`
` and for what purposes is that exposure necessary?`

This feature exposes user agent work on the main thread during a trace captured with JS Self Profiling API. This information is limited to high level categories of work that help web developers understand and improve the performance of their application.

` 02. Do features in your specification expose the minimum amount of information`
` necessary to enable their intended uses?`

Yes.

` 03. How do the features in your specification deal with personal information,`
` personally-identifiable information (PII), or information derived from`
` them?`

Does not expose PIIs.

` 04. How do the features in your specification deal with sensitive information?`

Markers expose activity timing that may be security-sensitive. See [Privacy and Security](#privacy-and-security) for the exposure restrictions and outstanding concerns; these mitigations are not a claim that all timing risks have been eliminated.

` 05. Do the features in your specification introduce new state for an origin`
` that persists across browsing sessions?`

No.

` 06. Do the features in your specification expose information about the`
` underlying platform to origins?`

Does not expose data about the underlying platform.

` 07. Does this specification allow an origin to send data to the underlying`
` platform?`

No.

` 08. Do features in this specification enable access to device sensors?`

No.

` 09. What data do the features in this specification expose to an origin? Please`
` also document what data is identical to data exposed by other features, in the`
` same or different contexts.`

Markers report sampled activity categories. Non-isolated contexts permit only `style` and `layout`; `script`, `gc`, `paint`, and `other` are restricted to cross-origin isolated contexts. Existing DOM APIs and CSSOM allow observation of style and layout work, which motivates the narrower non-isolated exposure without implying identical observability or no additional risk.

For work attributable to a specific document, a marker is exposed only if that document is same-origin with the profiler. Work not attributable to a single document, such as engine-wide garbage collection, is instead restricted to cross-origin isolated contexts. These restrictions mitigate timing-exposure risks but do not resolve all of the outstanding concerns described in [Privacy and Security](#privacy-and-security).

` 10. Do features in this specification enable new script execution/loading`
` mechanisms?`

No.

` 11. Do features in this specification allow an origin to access other devices?`

No.

` 12. Do features in this specification allow an origin some measure of control over`
` a user agent's native UI?`

No.

` 13. What temporary identifiers do the features in this specification create or`
` expose to the web?`

No temporary identifier created.

` 14. How does this specification distinguish between behavior in first-party and`
` third-party contexts?`

No distinction.

` 15. How do the features in this specification work in the context of a browser’s`
` Private Browsing or Incognito mode?`

Semantics should be unchanged.

` 16. Does this specification have both "Security Considerations" and "Privacy`
` Considerations" sections?`

Yes.

` 17. Do features in your specification enable origins to downgrade default`
` security protections?`

No.

` 18. How does your feature handle non-"fully active" documents?`

The JS Self Profiling API only capture samples from the Main thread and does not interact with non-fully active documents.

` 19. What should this questionnaire have asked?`
