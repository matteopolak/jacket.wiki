# Extensions/Service

> **API reference:** [Extensions/Service on the docs site](https://jacket.matteopolak.com/api/Extensions/Service) has every declaration with its signature, examples and source link.

Compile-time services.

A service is a long-lived program that compile-time code asks questions: one that keeps a
database connection open, say, so `#run` code can learn a query's types without connecting
on every compile. The compiler starts it the first time it is called (`jaic <file> -interp`),
keeps it running between calls, and restarts it when its sources change.

The service side (service.jai):

```jai,no_run
#import "String";
Service :: #import "Extensions/Service";

main :: () {
    Service.serve((request: string) -> Service.Status, string {
        return .OK, to_upper_copy(request);
    });
}
```

The compile-time side:

```jai,ignore
SERVICE :: #run tprint("%service.jai", #filepath);
#run {
    status, answer := Service.call(SERVICE, "hello");
    if status == {
        case .OK;          print("%\n", answer);
        case .PENDING;     Service.unknown("asking the service");   // editor only
        case .UNAVAILABLE; Service.unknown(answer);
        case .FAILED;      compiler_report(answer);
    }
}
```

Not run: it works at compile time, against a running service.

In a build, `call` waits for the answer. In the editor (a trusted workspace) it answers
`.PENDING` while the service works, and the editor checks the file again once the answer is
in. Untrusted workspaces run no compile-time code at all.

## Import

```jai
#import "Extensions/Service";
```

## Types

| Name | Summary |
| --- | --- |
| `Status` | What became of a `call`. |

## Procedures

| Name | Summary |
| --- | --- |
| `call` | Asks the service in the file `service` (absolute, or relative to the compiler's working directory). |
| `serve` | The service side: answers each request with `handler` until the compiler closes the input. |
| `unknown` | Stops the compile-time code that called it: its result is not known here (a reply was pending or unavailable). |

---

Generated from [`stdlib/Extensions/Service/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/Extensions/Service/module.jai) and its doc comments. Fix the source, not this page.
