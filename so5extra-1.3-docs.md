# so5extra-1.3 Documentation

This page contains documentation for so5extra v.1.3

# Obtaining And Building

The actual information about obtaining and using of so5extra can be found in [README.md](https://bitbucket.org/sobjectizerteam/so5extra/src/1.3-dev/README.md). Please look to that file for detailed information.

# What's New?

[v.1.3.1](so5extra-1.3-docs/history/v.1.3.1.md),
[v.1.3.0](so5extra-1.3-docs/history/v.1.3.0.md)

# Tutorials

so5extra contains several independed sublibraries:

* `so_5::extra::async_op`. Several implementation of async operations. Contains subcomponents `so_5::extra::async_op::time_unlimited` (async operations without a limit for execution time) and `so_5::extra::async_op::time_limited` (async operations with a time limit). For more information see: [Asynchronous Operations](so5extra-1.3-docs/tutorials/async_op.md).
* `so_5::extra::disp::asio_thread_pool`. A dispatcher which runs Asio's io_service::run() on a thread pool and schedules execution of event-handler via asio::post() facility. More information can be found here: [Asio's Thread Pool Dispatcher](so5extra-1.3-docs/tutorials/asio_thread_pool.md).
* `so_5::extra::env_infrastructures::asio::simple_mtsafe`. An implementation of thread-safe single threaded environment infrastructure on top of Asio. For more information see: [Asio-based Simple Multithread-safe Environment Infrastructure](so5extra-1.3-docs/tutorials/env_infrastructure_asio_mtsafe.md).
* `so_5::extra::env_infrastructures::asio::simple_not_mtsafe`. An implementation of not-thread-safe single threaded environment infrastructure on top of Asio. For more information see: [Asio-based Simple Not-multithread-safe Environment Infrastructure](so5extra-1.3-docs/tutorials/env_infrastructure_asio_not_mtsafe.md).
* `so_5::extra::enveloped_msg`. A set of tools for working with enveloped messages. See ["Just Envelope"](so5extra-1.3-docs/tutorials/enveloped_msg_just_envelope.md), ["Sending of Envelopes"](so5extra-1.3-docs/tutorials/enveloped_msg_sending.md) and ["Time-Limited Message Delivery"](so5extra-1.3-docs/tutorials/enveloped_msg_time_limited_delivery.md) for more details.
* `so_5::extra::mboxes::collecting_mbox`. An implementation of mbox which collects messages of type T and sends bunches of collected messages to the target mbox. More information about collecting_mbox can be found here: [Collecting Mbox](so5extra-1.3-docs/tutorials/collecting_mbox.md).
* `so_5::extra::mboxes::broadcast::fixed_mbox`. An implementation of mbox which broadcasts messages to a set of destination mboxes. More information about this broadcasting mbox type can be found here: [Broadcasting fixed_mbox](so5extra-1.3-docs/tutorials/broadcast_fixed_mbox.md).
* `so_5::extra::mboxes::proxy`. A proxy-mbox which delegates all calls to the underlying actual mbox. Such proxy simplifies development of custom mboxes. More information can be found here: [Proxy Mbox](so5extra-1.3-docs/tutorials/proxy_mbox.md).
* `so_5::extra::mboxes::retained_msg`. An implementation of mbox which holds the last sent message and automatically resend it to every new subscriber for this message type. More information about retained_msg mbox can be found here: [Retained Mbox](so5extra-1.3-docs/tutorials/retained_mbox.md).
* `so_5::extra::mboxes::round_robin`. An implementation of round-robin mbox which performs delivery of messages by round-robin scheme. More information about round-robin mbox can be found here: [Round-Robin Mbox](so5extra-1.3-docs/tutorials/round_robin_mbox.md).
* `so_5::extra::revocable_msg`. A set of tools for sending messages/signals those can be revoked. More information can be found here: [Revocable Messages](so5extra-1.3-docs/tutorials/revocable_msg.md).
* `so_5::extra::revocable_timer`. A set of tools for sending delayed/periodic messages/signals those can be revoked. More information can be found here: [Revocable Timers](so5extra-1.3-docs/tutorials/revocable_timers.md).
* `so_5::extra::shutdowner`. A tool to simplify prevention of SObjectizer shutdown in cases where some agents require more time for graceful shutdown (like storing caches to disk and stuff like that). More information about shutdowner can be found here: [Shutdowner](so5extra-1.3-docs/tutorials/shutdowner.md).
* `so_5::extra::sync`. A set of tools for performing synchronous interaction between agents (or threads if only mchains are used). More information can be found here: [Synchronous Interaction](so5extra-1.3-docs/tutorials/sync.md).