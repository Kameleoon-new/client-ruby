# Changelog
All notable changes to this project will be documented in this file.

## 3.25.0 - 2026-12-16
### Features
* Reduced the maximum size of a tracking request from 2.5 MB to 2 MB. Visitors whose data does not fit into a request are sent with the next one.
* Reduced the default configuration refresh interval (`refresh_interval_minute`) from 60 to 5 minutes.
* Switched to version 4 of the SDK configuration, where the targeting conditions of a segment form a tree of nested `AND` / `OR` groups.
* The Cookie targeting condition now supports the "without taking the name into account" operator.
* Added the `fetch_policy` parameter to [`get_remote_visitor_data`][get_remote_visitor_data]. It allows skipping the request to the Data API when remote visitor data was already fetched for the visitor. A skipped call returns an empty array. The filter is not taken into account: a call is skipped even if the visitor's previous fetch used another filter. Available policies:
  - `Kameleoon::Types::FetchPolicy.always`: fetches on every call. This is the default.
  - `Kameleoon::Types::FetchPolicy.per_session`: fetches once per visitor session.
  - `Kameleoon::Types::FetchPolicy.max_age(max_age_millisecond)`: fetches only if the previous fetch is older than the given number of milliseconds.
### Bug fixes
* Fixed an issue where an excluded targeting condition was met when its type was unknown to the SDK or its parameters were invalid (for example, an operator unknown to the SDK). Such a condition is now never met.
* Fixed an issue where an excluded targeting condition was met when the SDK could not evaluate it. This applies to a condition with an invalid value, and to a condition that refers to a segment or a feature flag that cannot itself be evaluated. Such a condition is now not met when the value or the reference is needed for the visitor.
* Fixed an issue where a targeting condition with an invalid regular expression raised an error from the SDK methods. Such a condition is now not met, and an error is logged.
* Fixed an issue where the "Elapsed time since first visit" and "Elapsed time since last visit" conditions compared the elapsed time in seconds with the condition value in milliseconds.
* Fixed an issue where the Custom data condition with a numeric operator read a non-numeric custom data value as `0`. Such a value is now skipped.
* The Custom data condition with the "is true" or "is false" operator now ignores the letter case of the custom data value (for example, `True`), as the other SDKs do.
* Fixed an issue where the Browser condition read the minor part of a version as a number (`90.01` as `90.1`). The version is now read as it is written.
* Fixed an issue where an update of the SDK configuration during a feature flag evaluation could return the default variation for a feature flag of a mutually exclusive group, or apply the holdout or consent settings of the new configuration. An evaluation now uses one configuration.
* Fixed an issue where a cookie without a value raised an error in the Cookie targeting condition. Such a cookie is now skipped, as is a custom data value that is `nil`.
* Fixed an issue where the Custom data condition with the "exact", "among values" or "regular expression" operator did not match a custom data value that is not a string (for example, `42`), or raised an error. Such a value is now read as a string, as with the other operators.
* Fixed an issue where a custom data value with an invalid byte sequence, or with an encoding that cannot be compared with the condition value, raised an error in the Custom data condition or prevented the other values from matching. The numeric, "is true" and "is false" operators now skip such a value. With the "regular expression" or "contains" operator, the other values are still compared, and if none of them matches, the condition is not met, whether it is included or excluded. The Cookie condition handles such a cookie value in the same way, and such a cookie name too, unless the value of that cookie does not match the condition value: then the cookie is ignored. A regular expression that times out on a value or a cookie name, when the application sets `Regexp.timeout`, is handled in the same way.
* Fixed an issue where adding the mapping identifier custom data again reset the state of the visitor already linked to the user ID. Such a visitor is now kept.

[get_remote_visitor_data]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#get_remote_visitor_data

## 3.24.0 - 2026-11-23
### Features
* Added the "greater than or equal to" (`>=`) and "less than or equal to" (`<=`) operators to the following targeting conditions:
  - App version
  - SDK type
  - Browser
  - Custom data (number)
  - Number of page views
  - Total number of visits
  - Number of visits today
  - Elapsed time since first visit
  - Elapsed time since last visit

  These operators will be available in the Kameleoon app with the platform release planned for December 2026.
### Bug fixes
* The Custom data condition with an unknown operator no longer raises an exception during targeting. An error is logged and the condition is evaluated as not met.
* Numeric Custom data comparisons use native floating-point precision for all five operators. Equality now requires the same parsed value, so `9.9999999999` and `10` compare as distinct numbers.

## 3.23.0 - 2026-11-19
### Features
* Real-time configuration streaming can now be enabled for server-side SDKs independently of client-side SDKs. The SDK reads the new `configUpdateMode` field of the configuration (`STREAMING` or `STREAMING_SERVER_ONLY` enables streaming) instead of `realTimeUpdate`.
* Added support for version strings containing pre-release and build metadata, in accordance with [Semantic Versioning](https://semver.org/#semantic-versioning-200). Pre-release and build metadata components are currently ignored, and the version is normalized to `major.minor.patch`.
### Bug fixes
* Fixed the SDK getting stuck without configuration updates when the real-time streaming connection could not be established (for example, when the streaming server answers with an error or with an empty response). The SDK now retries the connection once after 10 seconds and then falls back to polling, with the first poll after one minute (or `refresh_interval_minute` if it is shorter); each successful poll switches back to streaming once it is available again.
* Fixed the SDK getting stuck without configuration updates on a stalled streaming connection (e.g. one silently dropped by a NAT or load balancer). The SDK now treats 6 minutes of silence as a connection failure: it reconnects, and falls back to polling if the new connection stalls as well.
* Fixed configuration updates being missed while the streaming connection was temporarily down: the SDK handles the `connection-open-event` sent by the streaming server on every (re)connection and fetches the configuration only if it is newer than the one it holds.
* Fixed the SDK being left without configuration updates when the streaming connection could not be started at all (for example, when no thread could be created). The SDK now keeps polling in that case and retries streaming on the next poll.
* The SDK now logs an `INFO` message (`SSE connection: '...' was closed by server; reconnecting in ... s`) when the streaming server closes the real-time (SSE) connection. The streaming server recycles connections periodically and the SDK reconnects automatically, so this is expected behavior. Connection failures (error responses, network errors) are still logged as `ERROR`.

## 3.22.2 - 2026-09-23
### Bug fixes
* The SDK now keeps HTTP connections to the Kameleoon APIs alive and reuses them (via the [`net-http-persistent`](https://github.com/drbrain/net-http-persistent) gem, a new dependency), instead of opening a new TCP+TLS connection for every request. This removes a handshake round trip from every remote call (`get_remote_data`, `get_remote_visitor_data`, tracking) and reduces connection churn on the Data API under load. Connections idle for more than 15 seconds are reconnected before reuse, and all kept-alive connections are closed when the client is disposed.
* Removed the unused `em-http-request` and `em-synchrony` dependencies (and, transitively, `eventmachine`), which the SDK has not used since 2.2.0. Applications that relied on getting EventMachine through the SDK must now declare it themselves.
* Removed the `rest-client` dependency (and, transitively, `mime-types`, `http-cookie`, `netrc` and `http-accept`). The real-time SSE connection is now opened with `Net::HTTP` directly; behaviour is unchanged.
* Declared `concurrent-ruby`, which the SDK has always used, as an explicit dependency in the gemspec.
* Tracking requests are now sent from a bounded thread pool (at most 8 threads and 32 queued requests) instead of a new thread per request. Previously, a slow Data API combined with frequent `flush(visitor_code, instant: true)` calls could accumulate thousands of threads waiting on the request timeout. When the pool is saturated, the visitor data is kept and sent with the next tracking request instead of being dropped.
* Visitor data of a tracking request that failed with an exception is now marked as unsent and re-sent later. Previously it could stay in the transmitting state forever.

## 3.22.1 - 2026-09-11
### Bug fixes
* Reduced the load on the Data API during its outages. After a failed tracking request, the SDK sends only one visitor's data per tracking request until a request succeeds, instead of retrying with a full-size (up to 2.5 MB) request on every tracking interval. Once the Data API is reachable again, the accumulated visitor data is sent in full-size requests as usual.
* Reduced the load on the Automation API when access token requests fail. After a failed access token request (for example, during an outage or with invalid client credentials), the SDK does not request the token again for 5 minutes and sends the requests without an access token, instead of requesting the token again on every request. Concurrent requests now share one in-flight access token request instead of each requesting its own token.

## 3.22.0 - 2026-08-27
### Features
* Added the new [`is_ready?`][isReady] method, which returns `true` once the SDK has successfully loaded its configuration and is ready for use, and `false` otherwise (for example, while initialization is still in progress or has failed). Unlike [`wait_init`][waitInit], it returns immediately without blocking.
* Added support for SDK event handlers through the new [`set_event_handler`][setEventHandler] API:
  - `Kameleoon::Events::EventType::DATAFILE_UPDATE` notifies when the SDK data file (configuration) is updated with [polling](https://docs.kameleoon.com/developer-docs/feature-experimentation/technical-reference/technical-considerations#polling-default-%E2%80%8B) or [streaming](https://docs.kameleoon.com/developer-docs/feature-experimentation/technical-reference/technical-considerations#streaming-premium-option-%E2%80%8B) modes.
  - `Kameleoon::Events::EventType::HTTP_REQUEST` notifies when SDK HTTP requests complete successfully or fail.
  - HTTP request events include the request type, HTTP status or failure details, and request duration.
  - Passing `nil` to `set_event_handler` clears the handler for the selected event type.
* The [`on_update_configuration`](https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#on_update_configuration) method has been deprecated in favor of `set_event_handler` with the `DATAFILE_UPDATE` event type.
### Bug fixes
* Targeting conditions of a type unsupported by the SDK are now evaluated as `false` instead of `true`, so visitors are no longer targeted by conditions the SDK cannot evaluate.
* The [`wait_init`][waitInit] method now returns `false` as soon as the SDK fails to load its configuration, without waiting for background retries to sleep out the timeout. The failure which prevented the SDK from initializing is reported to the log. Once the SDK becomes ready, a subsequent `wait_init` call returns `true`.

[isReady]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#is_ready
[waitInit]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#wait_init
[setEventHandler]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#set_event_handler

## 3.21.0 - 2026-07-02
### Features
* [`wait_init`][wait_init] now accepts an optional `timeout_millisecond` argument to bound how long callers wait for the SDK to become ready. When omitted (or negative), [`config.default_timeout_millisecond`](https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#configure-the-client) is applied, so `wait_init` never blocks indefinitely. It returns `false` if the timeout elapses before the configuration is loaded.
### Bug Fixes
* Fixed a `Concurrent::IllegalOperationError` that could be raised during client initialization when using [concurrent-ruby 1.3.7](https://github.com/ruby-concurrency/concurrent-ruby/releases/tag/v1.3.7). The crash also prevented the background configuration refresh job from starting, causing the SDK configuration to remain stale until the server was restarted.

[wait_init]: https://docs.kameleoon.com/developer-docs/sdks/web-sdks/ruby-sdk#wait_init

## 3.20.0 - 2026-05-05
### Features
* Added support for **during the current visit** and **during any of the last visits** settings across the following targeting conditions:
  - Converted Goal
  - Feature Flag
  - Web Experiment
  - Personalization
  - Exclusive Campaign

## 3.19.0 - 2026-04-22
### Features
* Improved the performance of the [`get_data_file()`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_data_file) instance that is refreshed whenever the SDK configuration is updated.
* The [`get_feature_list`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_list) method has been deprecated in favor of `get_data_file()`.
* Added support for variation simulation when feature flags are **inactive (OFF state)** across the following methods:
  - [`get_variation`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_variation)
  - [`get_variations`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_variations)
  - [`feature_active?`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#feature_active)
  - This support is also extended to the following **deprecated methods**:
    - [`get_active_feature_list_for_visitor`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_active_feature_list_for_visitor)
    - [`get_active_features`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_active_features)
    - [`get_feature_variation_key`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_variation_key)
    - [`get_feature_variable`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_variable)
### Bug fixes
* Fixed an issue where permanently rejected Data API tracking requests (for example, responses with a `429` status code) prevented visitor sessions from being cleaned up. This could cause sessions to remain in memory indefinitely, leading to excessive RAM usage and potential server slowdowns.


## 3.18.0 - 2026-02-13
### Features
* Updated the allowed range for the [`tracking_interval_millisecond`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#additional-configuration). The new range is from **`1000` ms** (default) to **`5000` ms**, allowing a reduction in the number of tracking requests.
* Introduced a new `track` parameter for [`add_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#add_data). When set to `false`, the data is stored locally and used only for targeting evaluation; it is not sent to the Data API, helping to prevent duplicate data from being recorded. The default value is `true`. This behavior is consistent with the `track` parameter used in evaluation methods such as [`get_variation`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_variation).
* Introduced support for the Kameleoon [`ApplicationVersion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#applicationversion) data type, allowing the visitor’s application version to be set and used in targeting evaluation.


## 3.17.3 - 2026-01-22
### Bug fixes
* Resolved analyzer warnings introduced by stricter rules in [Ruby 3.4+](https://www.ruby-lang.org/en/news/2024/12/25/ruby-3-4-0-released/).

## 3.17.2 - 2026-01-21
### Bug fixes
* Refactored the `dispose` method to accept the required arguments, resolving analyzer warnings introduced in [Ruby 3.4+](https://www.ruby-lang.org/en/news/2024/12/25/ruby-3-4-0-released/).

## 3.17.1 - 2025-12-24
### Bug fixes
* Fixed an issue where **legal consent** was not taken into account during holdout evaluation.

## 3.17.0 - 2025-11-21
### Features
* Introduced a new [`get_data_file`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_data_file) method. This method returns the current SDK configuration (also known as the **data file**) used for evaluation and targeting. It is **not** intended for production use to fetch variations for every feature flag in the returned list, as it is not optimized for performance. For that purpose, use [`get_variations`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_variations) instead. `get_data_file` is mainly useful for debugging or QA, for example to let internal users manually select a variant for a specific feature flag in production.
* Updated evaluation and tracking logic to comply with GDPR requirements when consent is not given:
    - If behavior is **partially blocked**, the default variation will be returned.
    - If behavior is **completely blocked**, an exception will be thrown.

## 3.16.2 - 2025-10-31
### Bug fixes
* Fixed an issue where [`Conversion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#conversion)'s metadata initialized with a name was not tracked.

## 3.16.1 - 2025-10-16
### Bug fixes
* Fixed an issue where [Geolocation](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#geolocation) data was tracked incorrectly.

## 3.16.0 - 2025-08-29
### Features
* Added an `overwrite` flag to [`CustomData`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#customdata), used as the `overwrite` parameter during tracking.
* [`CustomData`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#customdata) can now be created using a `name`, in addition to the existing method of using an `index`.

## 3.15.0 - 2025-07-23
### Features
* Added the [`evaluate_audiences`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#evaluate_audiences) method. This method iterates over all Audiences Explorer segments, evaluates each one, and tracks the segments for which the visitor is targeted using the [`TARGETINGSEGMENT`](https://developers.kameleoon.com/apis/data-api-rest/all-endpoints/post-visit-events/) event.
### Bug fixes
* Fixed an issue where the SDK could incorrectly evaluate the **Kameleoon Segment** targeting condition as `false`.

## 3.14.0 - 2025-06-27
### Features
* Added support for using a Custom Data value for traffic bucketing instead of the default visitor code. [Learn More](https://help.kameleoon.com/create-feature-flag/#Advanced_Flag_Settings).

## 3.13.0 - 2025-05-26
### Features
* Added support for **304 (Not Modified)** responses from the SDK config service to avoid redundant updates and reduce traffic when the configuration hasn't changed.
* Added support for a **New**/**Returning** visitor breakdown filter in reports (requires calling [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_remote_visitor_data)).
### Fixed
* Fixed an issue where visitor data fields - [`Browser`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#browser), [`Device`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#device), and [`OperatingSystem`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#operatingsystem) - were all retrieved from the Data API and added to the visitor, even when only a subset of them was requested.

## 3.12.1 - 2025-04-08
### Bug fixes
* Changed the order in which **conversion** and **experiment** events are sent. This may lead to more accurate **visit**-level experiment reporting.

## 3.12.0 - 2025-04-02
### Features
* Added support for new conditions:
    - Exclusive Campaign
    - Experiment
    - Personalization

## 3.11.0 - 2025-03-24
### Features
* Added new optional parameters `negative` and `metadata` to the [`track_conversion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#track_conversion) method.
* Added new optional parameter `metadata` to the [`Conversion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#conversion) data constructor.

## 3.10.0 - 2025-03-18
### Features
* Added support for Contextual Bandit evaluations. Calling [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_remote_visitor_data) with the `cbs=true` flag is required for this feature to function correctly. Platform-wide release expected in March 2025.
* Added new configuration parameter `network_domain` to [`KameleoonClientConfig`](https://developers.kameleoon.com/ruby-sdk.html#initialize-the-client) and the [configuration](https://developers.kameleoon.com/ruby-sdk.html#configure-the-client) file. This parameter allows specifying a custom domain for all outgoing network requests.

## 3.9.0 - 2025-02-26
### Features
* Added SDK support for **Mutually Exclusive Groups**. When feature flags are grouped into a **Mutually Exclusive Group**, only one flag in the group will be evaluated at a time. All other flags in the group will automatically return their default variation.

## 3.8.0 - 2025-02-10
### Features
* Added SDK support for **holdout experiments**. Visitors assigned to a holdout experiment are excluded from all other rollouts and experiments, and consistently receive the default variation. For visitors not in a holdout experiment, the standard evaluation process applies, allowing them to be evaluated for all feature flags as usual. Platform-wide release expected in February 2025.

## 3.7.0 - 2024-12-16
### Features
* Added support for **simulated** variations.
* Added the [`set_forced_variation()`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#set_forced_variation) method. This method allows explicitly setting a forced variation for a visitor, which will be applied during experiment evaluation.
### Bug fixes
* Fixed an issue where the [`Variation.active?`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#variation) method raised `NameError`.

## 3.6.1 - 2024-11-20
### Bug fixes
* Resolved an issue where the validation of [top-level domains](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#configure-the-client) for `localhost` resulted in incorrect failures. The SDK now accepts the provided domain without modification if it is deemed invalid and logs an [error](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#log-levels) to notify you of any issues with the specified domain.

## 3.6.0 - 2024-11-14
### Features
* Introduced a new `visitor_code` parameter to [`RemoteVisitorDataFilter`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#using-parameters-in-get_remote_visitor_data). This parameter determines whether to use the `visitor_code` from the most recent previous visit instead of the current `visitor_code`. When enabled, this feature allows visitor exposure to be based on the retrieved `visitor_code`, facilitating [cross-device reconciliation](https://developers.kameleoon.com/core-concepts/cross-device-experimentation/). Default value of the parameter is `true`.
### Bug fixes
* Fixed an issue with the [`Page URL`](https://developers.kameleoon.com/feature-management-and-experimentation/using-visit-history-in-feature-flags-and-experiments/#benefits-of-calling-getremotevisitordata) and [`Page Title`](https://developers.kameleoon.com/feature-management-and-experimentation/using-visit-history-in-feature-flags-and-experiments/#benefits-of-calling-getremotevisitordata) targeting conditions, where the condition evaluated all previously visited URLs in the session instead of only the current URL, corresponding to the latest added [`PageView`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#pageview).<br/>
**NOTE**: This change may impact your existing targeting. Please review your targeting conditions to ensure accuracy.

## 3.5.0 - 2024-10-04
### Features
* Introduced new evaluation methods for clarity and improved efficiency when working with the SDK:
  - [`get_variation`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_variation)
  - [`get_variations`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_variations)
* These methods replace the deprecated ones:
  - [`get_feature_variation_key`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_feature_variation_key)
  - [`get_feature_variable`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_feature_variable)
  - [`get_active_features`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_active_features)
  - [`get_feature_variation_variables`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_feature_variation_variables)
* A new version of the [`feature_active?`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#feature_active) method now includes an optional `track` parameter, which controls whether the assigned variation is tracked (default: `true`).
* Enhanced top-level domain validation within the SDK. The implementation now includes automatic trimming of extraneous symbols and provides a [warning](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#log-levels) when an invalid domain is detected.
* Enhanced the [`get_engine_tracking_code`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#getenginetrackingcode) method to properly handle `JS` and `CSS` variables.

## 3.4.0 - 2024-08-15
### Features
* Improved the tracking mechanism to consolidate multiple visitors into a single request. The new approach combines information on all affected visitors into one request, which is sent once per interval.
* Added a new parameter `instant` of the [`flush`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#flush) method. If the parameter's value is `true` the visitor's data is tracked instantly. Otherwise, the visitor's data will be tracked with next tracking interval. Default value of the parameter is `false`.
* Added new configuration parameter `tracking_interval_millisecond` to [`KameleoonClientConfig`](https://developers.kameleoon.com/ruby-sdk.html#initialize-the-client) and the [configuration](https://developers.kameleoon.com/ruby-sdk.html#configure-the-client) file, which is used to set interval for tracking requests. Default value is `1000` milliseconds.
* New Kameleoon Data type [`UniqueIdentifier`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#uniqueidentifier) is introduced. It will be used in all methods instead of `is_unique_identifier` parameter. All usages of the `is_unique_identifier` parameter in the methods are marked as deprecated:
    - [`flush`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#flush)
    - [`track_conversion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#track_conversion)
    - [`get_feature_variation_key`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_feature_variation_key)
    - [`get_feature_variable`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_feature_variable)
    - [`feature_active?`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#feature_active)
    - [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_remote_visitor_data)
* Enhanced [logging](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#logging):
  - Introduced [log levels](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#log-levels):
    - `NONE`
    - `ERROR`
    - `WARNING`
    - `INFO`
    - `DEBUG`
  - Added support for [custom logger](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#custom-handling-of-logs) implementations.
* Changed the parameter `verbose_mode` in object [`KameleoonClientConfig`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#configure-the-client) the deprecated.
### Bug fixes
* Resolved an issue where the [`flush(nil, is_unique_identifier)`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#flush) method was incorrectly sending requests with `is_unique_identifier` applied to each visitor. Now, `is_unique_identifier` is only considered if `visitor_code` is provided and not nil.
* Fixed an issue that caused duplicate entries in feature flag results for both anonymous and authorized/identified visitors during data reconciliation. This problem occurred when custom data of type mapping ID was not consistently sent for all sessions.

## 3.3.0 - 2024-06-21
### Features
* The [Likelihood to convert](https://developers.kameleoon.com/feature-management-and-experimentation/using-visit-history-in-feature-flags-and-experiments) targeting condition is now available. Pre-loading the data is required using [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#get_remote_visitor_data) with the `kcs` parameter set to `true`.
* Added [`get_active_features`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#getactivefeatures) method. It retrieves information about the active feature flags that are available for a specific visitor code. This method replaces the deprecated [`get_active_feature_list_for_visitor`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#getactivefeaturelistforvisitor) method.

## 3.2.0 - 2024-05-22
### Features
* New targeting conditions are now available (some of them may require [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk#getremotevisitordata) pre-loaded data)
  - Browser Cookie
  - Operating System
  - IP Geolocation
  - Kameleoon Segment
  - Target Feature Flag
  - Previous Page
  - Number of Page Views
  - Time since First Visit
  - Time since Last Visit
  - Number of Visits Today
  - Total Number of Visits
  - New or Returning Visitor
* New Kameleoon Data types were introduced:
  - [`Cookie`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#cookie)
  - [`OperatingSystem`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#operatingsystem)
  - [`Geolocation`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#geolocation)
* Changed the parameter `title` in object [`PageView`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#pageview) to optional.
### Bug fixes
* Stability and performance improvements

## 3.1.1 - 2024-02-27
### Bug fixes
* Stability and performance improvements

## 3.1.0 - 2024-02-22
### Features
* Added support for additional Data API servers across the world for even faster network requests.
* Increased limit for requests to Data API: [rate limits](https://developers.kameleoon.com/apis/data-api-rest/overview/#rate-limits)
* Added [`get_visitor_warehouse_audience`](https://developers.kameleoon.com/ruby-sdk.html#get_visitor_warehouse_audience) method to retrieve all data associated with a visitor's warehouse audiences and adds it to the visitor.
### Bug fixes
* Stability and performance improvements

## 3.0.0 - 2023-12-13
### Breaking changes
* Removed all previously deprecated methods and exceptions related to **experiments** (use feature experiments instead):
  * Methods:
    - `trigger_experiment`
    - `get_variation_associated_data`
    - `get_experiment_list`
    - `get_experiment_list_for_visitor`
  * Exceptions:
    - `ExperimentConfigurationNotFound`
    - `NotTargeted`
    - `NotAllocated`
    - `SiteCodeDisabled`
* Removed all other methods that were deprecated in 2.x versions:
    - `obtain_visitor_code`
    - `activate_feature`
    - `obtain_variation_associated_data`
    - `obtain_feature_variable`
    - `retrieve_data_from_remote_source`
* Changed the following classes, methods, and exceptions:
    * Classes:
        - Renamed `ClientConfig` to [`KameleoonClientConfig`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#initializing-the-kameleoon-client)
        - Renamed `ClientFactory` to [`KameleoonClientFactory`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#kameleoonclientfactory)
        - Renamed `Client` to [`KameleoonClient`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#initializing-the-kameleoon-client)
    * Methods:
        - Renamed `get_feature_all_variables` method to [`get_feature_variation_variables`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_variation_variables)
        - Removed `make_from_yaml` method from [`KameleoonClientConfig`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#initializing-the-kameleoon-client). If you used the method please use `read_from_yaml` instead.
    * Exceptions:
        - Renamed `VisitorCodeNotValid` to `VisitorCodeInvalid`
        - Renamed `FeatureConfigurationNotFound` to `FeatureNotFound`
        - Renamed `VariationConfigurationNotFound` to `FeatureVariationNotFound`
        - Renamed `CredentialsNotFound` to `ConfigCredentialsInvalid`
        - Added `SiteCodeIsEmpty` exception, which the [`KameleoonClientFactory.create`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#create) method raises if the specified site code parameter is `nil` or empty.
* Changed [configuration fields](https://developers.kameleoon.com/ruby-sdk.html#additional-configuration):
    - removed `visitor_data_maximum_size` field
    - renamed `configuration_refresh_interval` to [`refresh_interval_minute`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#additional-configuration)
    - renamed `default_timeout` to [`default_timeout_millisecond`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#additional-configuration)
    - changed [`client_id`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#additional-configuration) and [`client_secret`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#additional-configuration) to required fields. `Exception::ConfigCredentialsInvalid` is now raised if `client_id` and `client_secret` are not specified.
* Added new exception [`Exception::FeatureEnvironmentDisabled`] indicating that the feature flag is disabled for certain environments. The following methods can throw the new exception:
    - [`get_feature_variation_key`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_variation_key)
    - [`get_feature_variable`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_variable)
    - [`get_feature_variation_variables`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_feature_variation_variables)
* Removed `top_level_domain` parameter from [`get_visitor_code`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_visitor_code).
* Reworked [`CustomData`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#customdata):
    - Changed the data type of the `id` field to `Integer`
    - Removed the `value` hash parameter due to the deprecation

### Features
* Added new parameters for [`KameleoonClientConfig`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#initializing-the-kameleoon-client):
    - `session_duration_minute`
    - `top_level_domain`
* Added [`set_legal_consent`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#set_legal_consent) method to determine the types of data Kameleoon includes in tracking requests. This helps you adhere to legal and regulatory requirements while responsibly managing visitor data. You can find more information in the [Consent management policy](https://help.kameleoon.com/consent-management-policy/).
* Added new error `Exception::SiteCodeIsEmpty` which is raised if provided site code is `nil` or empty.

### Bug fixes
* Stability and performance improvements

## 2.3.0 - 2023-10-02
### Features
* We are pleased to introduce an enhancement that simplifies the configuration of the `Kameleoon::Client`. We have added a configuration option called [`Kameleoon::ClientConfig`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#initializing-the-kameleoon-client). With this option, you don't need an external settings file when you initialize the client. You can apply the new configuration option using the [`Kameleoon::ClientFactory.create`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#create) method.

## 2.2.0 - 2023-09-14
### Features
* Added [`get_remote_visitor_data`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#get_remote_visitor_data) method to fetch a visitor's remote data (with an optional capability to add the fetched data to the visitor)
### Bug fixes
* Stability and performance improvements

## 2.1.1 - 2023-08-28
### Features
* Added new conditions for targeting:
    - `Visitor Code`
    - `SDK Language`
    - [`Page Title & Page Url`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#pageview)
    - [`Browser`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#browser)
    - [`Device`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#device)
    - [`Conversion`](https://developers.kameleoon.com/feature-management-and-experimentation/web-sdks/ruby-sdk/#tracking-conversion)
### Bug fixes
* Stability and performance improvements

## 2.1.0 - 2023-04-20
* Added update campaigns and feature flag configurations instantaneously with Real-Time Streaming Architecture: [`Documentation`](https://developers.kameleoon.com/ruby-sdk.html#streaming) or [`Product Updates`](https://www.kameleoon.com/en/blog/real-time-streaming)
* Added a new methods:
    - [`on_update_configuration`](https://developers.kameleoon.com/ruby-sdk.html#on_update_configuration) to handle events when configuration data is updated in real time.
    - [`get_engine_tracking_code`](https://developers.kameleoon.com/ruby-sdk.html#get_engine_tracking_code) which can be used to simplify utilization of hybrid mode
* Renaming of methods:
    - `obtain_feature_variable` -> [`get_feature_variable`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_variable)
    - `retrieve_data_from_remote_source` -> [`get_remote_date`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_variable)
* Added possibility for [`CustomData`](https://developers.kameleoon.com/ruby-sdk.html#customdata) to use variable argument list of values

## 2.0.0 - 2023-02-02
* Significantly improved configuration load time
* Added support of new feature flag rules:
    - [`get_feature_variation_key`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_variation_key)
    - [`get_feature_variable`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_variable)
    - [`get_feature_all_variables`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_all_variables)
    - `activate_feature` -> [`feature_active?`](https://developers.kameleoon.com/ruby-sdk.html#feature_active)
* Methods added for obtaining experiment and feature flag:
    - [`get_experiment_list`](https://developers.kameleoon.com/ruby-sdk.html#experiment_list)
    - [`get_experiment_list_for_visitor`](https://developers.kameleoon.com/ruby-sdk.html#experiment_list_for_visitor)
    - [`get_feature_list`](https://developers.kameleoon.com/ruby-sdk.html#get_feature_list)
    - [`get_active_feature_list_for_visitor`](https://developers.kameleoon.com/ruby-sdk.html#get_active_feature_list_for_visitor)
* Renaming of methods:
    - `obtain_visitor_code` -> [`get_visitor_code`](https://developers.kameleoon.com/ruby-sdk.html#get_visitor_code)
    - `obtain_variation_associated_data` -> [`get_variation_associated_data`](https://developers.kameleoon.com/ruby-sdk.html#get_variation_associated_data)
* Changes in Kameleoon Data:
    - Added Kameleoon [`Device`](https://developers.kameleoon.com/ruby-sdk.html#device) data. Possible values are: **PHONE**, **TABLET**, **DESKTOP**.
    - Added possibility to set [`UserAgent`](https://developers.kameleoon.com/ruby-sdk.html#useragent).
    - Removed Kameleoon `Interest` data.
* Renaming of exceptions:
    - `NotActivated` -> `NotAllocated`
* Removed blocking mode of SDK.
* Added support of `is among the values` operator for Custom Data
* Added support for **Experiment** & **Exclusive Campaign** conditions. Related to [`trigger_experiment`](https://developers.kameleoon.com/ruby-sdk.html#trigger_experiment)

## 1.1.2 - 2022-07-08
* Significantly improved SDK stability

## 1.1.1 - 2022-07-04
* Fixed using default value if [`actions_configuration_refresh_interval`](https://developers.kameleoon.com/ruby-sdk.html#additional-configuration) parameter is not set in config file

## 1.1.0 - 2022-04-12
* Added method for retrieving data from remote source: [`retrieve_data_from_remote_source`](https://developers.kameleoon.com/ruby-sdk.html#retrieve_data_from_remote_source)

## 1.0.10 - 2022-02-28
* Added support of multi-environment for feature flags, Related to [`activate_feature`](https://developers.kameleoon.com/ruby-sdk.html#activate_feature), [`obtain_feature_variable`](https://developers.kameleoon.com/ruby-sdk.html#obtain_feature_variable)
* Fixed issue with multiple adding CustomData with different values. Related to [`add_data`](https://developers.kameleoon.com/ruby-sdk.html#adddata)
* Added checking for status of site_code (Enable / Disable). Related to [`activate_feature`](https://developers.kameleoon.com/ruby-sdk.html#activate_feature) and trigger_experiment[`trigger_experiment`](https://developers.kameleoon.com/ruby-sdk.html#trigger_experiment)

## 1.0.9 - 2021-11-25
* Fix issues when [`obtain_variation_associated_data`](https://developers.kameleoon.com/ruby-sdk.html#obtain_variation_associated_data) and [`obtain_feature_variable`](https://developers.kameleoon.com/ruby-sdk.html#obtain_feature_variable) return wrong values
* Fix issue when activate_feature[`activate_feature`](https://developers.kameleoon.com/ruby-sdk.html#activate_feature) doesn't send tracking data
* Fix issue when activate_feature[`obtain_feature_variable`](https://developers.kameleoon.com/ruby-sdk.html#obtain_feature_variable) doesn't return JSON values
* Fix targeting issue when activate_feature[`activate_feature`](https://developers.kameleoon.com/ruby-sdk.html#activate_feature) and trigger_experiment[`trigger_experiment`](https://developers.kameleoon.com/ruby-sdk.html#trigger_experiment) can be not target.
* Fix issue when tracking request sends many times instead of once. Related to activate_feature[`activate_feature`](https://developers.kameleoon.com/ruby-sdk.html#activate_feature) and trigger_experiment[`trigger_experiment`](https://developers.kameleoon.com/ruby-sdk.html#trigger_experiment)
* Fix wording: Correct VariationConfigurationNotFound wording.

## 1.0.8
* Fix issue: Allow Integer for default visitorCode.

## 1.0.7
* Fix issue: Allow default visitorCode length till 255 chars.
* New exception: raise VisitorCodeNotValid if visitorCode is empty or too long.

## 1.0.6
* Fix issue: experiments with status DEVIATED were not fetched.

## 1.0.5
* Fix issue: tracking experiment without data
* Added 'Kameleoon-Client' header with version for tracking requests

## 1.0.4
* Fix issue: targeting experiment without segment

## 1.0.3
* Add verbose mode, complete tests

## 1.0.2
* Remove TLS warning

## 1.0.1
* Fix multiple exceptions names.
* Return Hash for `obtain_variation_associated_data`.
* Update entry for `actions_configuration_refresh_interval` to accept only number as amount of minutes.

## 1.0.0
* Create new Kameleoon client ruby SDK
