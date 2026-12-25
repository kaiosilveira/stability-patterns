**Status:** 5 of the 12 stability patterns from "Release it!" are implemented, [Steady State](https://github.com/kaiosilveira/nodejs-steady-state) is in progress and the remaining ones are planned. Check out the [#Roadmap](#roadmap) section below for details on what comes next.

# Stability Patterns

When it comes to software engineering, production is a dangerous place for your newborn system to be in. As soon as you do the first release, your system becomes a possible victim of all kinds of failures, internal and external to it, and there is a good chance that all hell will break loose, sometimes even multiple times in a single day. That's why in this series I'll be implementing, documenting and talking about some of the most common stability patterns, using Nygard's book "Release it!" as a standard reference.

## Technical details

All patterns are implemented with Typescript, using NodeJS and a thin layer of Express. Some sample projects for the patterns were forked from our public [nodejs-ts-express-template](https://github.com/unicornlauncher/nodejs-ts-express-template), which already implements some of the patterns being discussed, which is the case for the Handshaking Pattern, for instance. Unit tests were implemented using `jest` and the continuous integration pipeline is implemented using GitHub Actions.

## Roadmap

The roadmap for this project is publicly visible in the [Stability Patterns Roadmap](https://github.com/users/kaiosilveira/projects/4/views/1) project. Check it out if you're curious about what will be implemented in the near future and my ideas of examples.

## The stability patterns catalog

| Pattern               | Failure it handles                                                            | Evidence                                    | Status      | Repo                                                                             |
| --------------------- | ----------------------------------------------------------------------------- | ------------------------------------------- | ----------- | -------------------------------------------------------------------------------- |
| Timeouts              | Calls that hang indefinitely waiting for a response that might never come     | Unit tests                                  | Implemented | [nodejs-timeouts](https://github.com/kaiosilveira/nodejs-timeouts)               |
| Circuit Breaker       | Repeated calls to a dependency that is already failing                        | Unit tests, load test walkthrough in README | Implemented | [nodejs-circuit-breaker](https://github.com/kaiosilveira/nodejs-circuit-breaker) |
| Bulkheads             | A failure in one part of the system exhausting resources shared by others     | -                                           | Planned     | -                                                                                |
| Steady State          | Resources (logs, data, caches) growing until someone has to step in           | Unit tests                                  | In progress | [nodejs-steady-state](https://github.com/kaiosilveira/nodejs-steady-state)       |
| Fail Fast             | Expensive work being done for requests that are going to fail anyway          | Unit tests, sample requests in README       | Implemented | [nodejs-fail-fast](https://github.com/kaiosilveira/nodejs-fail-fast)             |
| Let It Crash          | Components left running in an unknown or corrupted state                      | Unit tests, load test logs in README        | Implemented | [nodejs-let-it-crash](https://github.com/kaiosilveira/nodejs-let-it-crash)       |
| Handshaking           | Requests being sent to a server that is not ready to handle them              | Unit tests                                  | Implemented | [nodejs-handshaking](https://github.com/kaiosilveira/nodejs-handshaking)         |
| Test Harnesses        | Remote systems misbehaving in ways that regular integration tests can't mimic | -                                           | Planned     | -                                                                                |
| Decoupling Middleware | Tightly coupled systems propagating failures to each other                    | -                                           | Planned     | -                                                                                |
| Shed Load             | More incoming demand than the system has capacity to serve                    | -                                           | Planned     | -                                                                                |
| Create Back Pressure  | Unbounded queues building up behind a slow consumer                           | -                                           | Planned     | -                                                                                |
| Governor              | Automation making harmful changes faster than humans can react                | -                                           | Planned     | -                                                                                |

[Circuit breaker](https://github.com/kaiosilveira/nodejs-circuit-breaker): A circuit breaker in software engineering mimics the original mechanism used in electric engineering to protect circuits from burning down completely in case of failure. Circuit breaker protects your application of performing calls that would probably fail anyway by not executing them in the first place. It contains three states:

- `CLOSED`: Requests flow normally through
- `OPEN`: Requests do not flow through and the operation is refused
- `HALF_OPEN`: Next request is evaluated by the circuit breaker code, if it succeeds, the circuit state is changed to `CLOSED`, otherwise, it goes back to `OPEN`

[Let it crash](https://github.com/kaiosilveira/nodejs-let-it-crash): We start to understand production when we decide to give up of component-level stability in favor of system-level stability. This means that, sometimes, it's just better to let a component crash miserably and recreate it from scratch than trying to keep it alive at all costs.

[Timeouts](https://github.com/kaiosilveira/nodejs-timeouts): Timeouts are a great way of avoiding slow responses and cascading failures, they help protect our systems from hanging indefinitely while waiting for a response that might never come.

[Fail fast](https://github.com/kaiosilveira/nodejs-fail-fast): Software systems eventually fail. They fail because of many reasons, but especially because of malformed inputs. In such cases, it's always better to _fail fast_, i.e., before compromising a lot of expensive resources in an optimistic attempt to execute an operation just to fail miserably later, making clients wait for much more time than they should.

[Handshaking](https://github.com/kaiosilveira/nodejs-handshaking): In **TCP**, to establish a connection, the client and the server should agree on the health of each other. This agreement is performed via a process called _handshake_. This pattern brings some perspective on how to mimic this approach when using HTTP.
