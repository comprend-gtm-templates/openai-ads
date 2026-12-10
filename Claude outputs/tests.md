# Tests

Source: https://developers.google.com/tag-platform/tag-manager/templates/tests and the Test APIs section of https://developers.google.com/tag-platform/tag-manager/templates/api.

The Tests tab runs the Code tab in a controlled environment. Each test is a snippet of sandboxed JavaScript with five extra globals. Tests are the only automated check a template gets, and they are what makes a later change safe, so every template ships with them.

## Test APIs (globals, no `require`)

| API | Use |
| --- | --- |
| `runCode(data)` | Runs the Code tab with `data` as the global `data`. Returns the variable's value for `MACRO` templates, `undefined` for tags. Can be called several times in one test. |
| `assertThat(actual[, message])` | Fluent value assertions (matchers below). A failed assertion stops that test only. |
| `assertApi(apiName)` | `.wasCalled()`, `.wasNotCalled()`, `.wasCalledWith(...args)`, `.wasNotCalledWith(...args)` on any sandbox API or on `gtmOnSuccess` / `gtmOnFailure`. |
| `mock(apiName, valueOrFn)` | Replaces an API. A function is called in place of the API with the real arguments; anything else is returned as the result. Reset before each test. |
| `mockObject(apiName, object)` | Replaces an API that returns an object (`localStorage`, `templateStorage`, `JSON`). Reset before each test. |
| `fail([message])` | Fails the current test immediately. |

`assertThat` matchers: `isUndefined`, `isDefined`, `isNull`, `isNotNull`, `isTrue`, `isFalse`, `isTruthy`, `isFalsy`, `isNaN`, `isNotNaN`, `isInfinity`, `isNotInfinity`, `isEqualTo` (deep), `isNotEqualTo`, `isAnyOf`, `isNoneOf`, `isStrictlyEqualTo`, `isNotStrictlyEqualTo`, `isGreaterThan`, `isGreaterThanOrEqualTo`, `isLessThan`, `isLessThanOrEqualTo`, `contains`, `doesNotContain`, `containsExactly`, `doesNotContainExactly`, `hasLength`, `isEmpty`, `isNotEmpty`, `isArray`, `isBoolean`, `isFunction`, `isNumber`, `isObject`, `isString`.

`isEqualTo` compares arrays and objects by value, so a captured payload can be asserted in one line.

## What the harness does for you, and what it does not

- `gtmOnSuccess` and `gtmOnFailure` are injected by the harness as tracked stubs. Do not put them in the `data` passed to `runCode`; assert them with `assertApi('gtmOnSuccess').wasCalled()`.
- Unmocked APIs run for real where that makes sense (`makeString`, `getType`, `encodeUriComponent`, `JSON`, `Math`, `templateStorage`) and are no-ops or return `undefined` where it does not (`injectScript`, `sendPixel`). Mock anything whose arguments or callbacks the test needs to observe.
- Permission checks do not run on mocked APIs, and field validation does not run at all. Tests can therefore feed shapes the UI would reject (empty strings, duplicates, wrong types). That is a feature: the code must survive what a mapped variable can deliver.
- Storage (`templateStorage`, `templateDataStorage`) persists across `runCode` calls within one test, which is how once-per-page logic and tick-based timers are tested. It resets between tests.
- Test code runs in the same sandbox as the Code tab. When a test itself calls `JSON.parse`, `Object.keys` or `Math.round`, it needs its own `const JSON = require('JSON');` at the top of that block; without it the editor throws "Attempting to use undeclared variable".

## Tests-tab constraints

- Keep a template to 20 tests at most. The tab slows down noticeably with more, so branches of the same area share a test (see "Sharing a test between branches").
- Test names cannot contain `.` or `:`. Use hyphens or plain words: `3 - Fails when Tag ID is missing`, not `3. Fails: Tag ID missing`.
- Each test is independent. Variables declared with `let` or `const` in one test do not leak into the next, so the same name can be reused.
- The tab has an optional shared **setup** block that runs before every test; the `.tpl` stores it under `setup:`. Use it for `let r;` style declarations or a shared mock, not for `runCode`.
- Run order is the list order; tests can be disabled individually. Keep the happy path first so the console reads top-down.

## `tests.js` format

Deliver tests as one file the user can paste from. One block per test, separated by a banner whose middle line is `<number> - <test name>`. Tests are numbered from 1 in file order. The banner line is the test name to enter in the Tests tab, number included (`1 - Injects ktag with the Tag ID as the tid parameter`), so the editor list and the file stay aligned and a failing test is found by number. The hyphen is a legal character in test names; `.` and `:` are not.

To add a test to an existing file, append it with the next number; renumber only when the user asks, because the numbers are already in their editor. When the file already holds 20 tests, add a `runCode` call to the test of that area instead of a new test.

```js
// Kenshoo Tag: GTM custom template tests.
//
// Each block below is one test for the template editor's Tests tab. Add a
// test, name it exactly as the banner line (number included), and paste the
// code between that banner and the next one. createArgumentsQueue and
// injectScript are mocked so nothing touches the window or the network; the
// rest of the standard library runs.

// ============================================================================
// 1 - Injects ktag with the Tag ID as the tid parameter
// ============================================================================
let injectedUrl, cacheToken;
mock('createArgumentsQueue', function(fnKey, arrayKey) {
  return function(command, tagId, userId) {};
});
mock('injectScript', function(url, onSuccess, onFailure, token) {
  injectedUrl = url;
  cacheToken = token;
});

runCode({ tag_id: 'KT-N3EC2-3EB' });

assertThat(injectedUrl).isEqualTo('https://resources.xg4ken.com/js/v2/ktag.js?tid=KT-N3EC2-3EB');
assertThat(cacheToken).isEqualTo(injectedUrl);

// ============================================================================
// 2 - Fails without injecting anything when the Tag ID is missing
// ============================================================================
let injected = false;
mock('createArgumentsQueue', function(fnKey, arrayKey) {
  return function(command, tagId, userId) {};
});
mock('injectScript', function(url, onSuccess, onFailure, token) {
  injected = true;
});

runCode({ tag_id: '' });

assertThat(injected).isFalse();
assertApi('gtmOnFailure').wasCalled();
assertApi('gtmOnSuccess').wasNotCalled();
```

Write the mocks with the real parameter names so the next reader sees the vendor's call shape. There is no `arguments` in the sandbox, so a mock that captures a variadic call must declare the parameters it expects.

When the user is editing an existing `.tpl` rather than pasting, hand them the YAML shape instead (below), with the same numbered names.

## What to cover

Cover every distinct branch below, but not with one test each: a template has at most 20 tests. Give each area one test (event naming, request and credentials, each data group, each user-data group, attribution, each callback outcome) and each branch of that area one `runCode` call in it. Name the test after the behaviour of the area rather than the input:

**Tags**
- Happy path: the right URL, payload or window keys, and `gtmOnSuccess` called.
- Each required field missing or blank: nothing sent, `gtmOnFailure` called, `gtmOnSuccess` not called.
- Each optional field present and absent (the argument is passed, or it is omitted, not passed as `undefined` where the vendor would choke).
- Trimming, encoding and coercion of inputs.
- Each callback outcome from the injected script or HTTP request: success, failure (and for server, non-2xx status).
- Any once-only or stateful behaviour across several `runCode` calls.
- Any environment switch (`environment: 'staging'`, debug mode forcing validate-only).

**Variables**
- Expected value for a normal input.
- `undefined` (or the documented fallback) for missing, blank and wrong-type inputs.
- Each precedence rule when several sources are merged (explicit beats automatic, first match wins).
- Falsy-but-valid values preserved (`0`, `false`, `''` when meaningful).
- Empty table, table with no match, table with duplicate keys.

Server tags: mock `getEventData` as a function switching on the key, or with `mockObject` when the code reads many keys; mock `sendHttpRequest` to return an object with a `.then(onSuccess, onFailure)` that calls the right branch synchronously; mock `getContainerVersion` to flip debug mode.

```js
mock('getEventData', function(key) {
  return ({ event_name: 'purchase', currency: 'SEK', value: '129.5' })[key];
});
mock('sendHttpRequest', function(url, options, body) {
  captured = { url: url, options: options, body: body };
  return { then: function(onSuccess) { onSuccess({ statusCode: 200, headers: {}, body: '' }); } };
});
```

## Sharing a test between branches

`runCode` can be called several times in one test. Keep the mocks, and change what they read between the calls: a shared event object, or a variable the mock returns. Comment each call with the branch it covers.

```js
// ============================================================================
// 6 - Converts amounts with the minor unit of the currency
// ============================================================================
const JSON = require('JSON');

const evt = { event_name: 'purchase', currency: 'JPY', value: 1000 };
mock('getEventData', function(key) { return evt[key]; });

let body;
mock('sendHttpRequest', function(url, options, requestBody) {
  body = JSON.parse(requestBody);
  return { then: function(onSuccess, onFailure) { onSuccess({ statusCode: 200, headers: {}, body: '' }); } };
});

// No decimals: the value is already in the minor unit.
runCode({ pixel_id: 'PX', api_key: 'KEY' });
assertThat(body.events[0].data.amount).isEqualTo(1000);

// Three decimals.
evt.currency = 'KWD';
evt.value = 1.234;
runCode({ pixel_id: 'PX', api_key: 'KEY' });
assertThat(body.events[0].data.amount).isEqualTo(1234);
```

`assertApi` counts calls across the whole test and cannot be reset. That limits what can share a test:

- One test per callback outcome. Once a test has triggered both `gtmOnSuccess` and `gtmOnFailure`, neither `wasNotCalled` nor a second `wasCalled` proves anything. Success, a failed status and a rejected request each get their own test.
- A `wasNotCalled` assertion on any API goes before the first `runCode` call that is meant to call it.
- To check how often or with what a mocked API was called in each run, count or collect inside the mock instead of using `assertApi`.

A failed assertion stops its test and hides the assertions after it, so a shared test reports one problem at a time. Put the most important assertion of each call first, and say in the reply that later assertions in a failing test were not reached.

## How tests look in an exported `.tpl`

The `___TESTS___` section is YAML. Reading it matters when a user pastes a `.tpl`; writing it matters when they ask for a `.tpl` diff.

```yaml
___TESTS___

scenarios:
- name: 1 - Basic subdomain
  code: |-
    r = runCode({ url: 'https://www.sub.example.com/path?x=1#y' });
    assertThat(r).isEqualTo('example.com');
- name: 2 - Handles undefined
  code: |-
    r = runCode({});
    assertThat(r).isEqualTo(undefined);
setup: let r;
```

`scenarios` is a list of `name` and `code` (block scalar `|-`). An optional top-level `setup` holds the shared block. An empty tab is `scenarios: []`.
