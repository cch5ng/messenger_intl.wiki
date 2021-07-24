## issue symptom

prereq: set up 2 users, different languages, who are connected on app

to reproduce:

* send chat message from nonEnglish user

* result: sender view shows the message but recipient view does not show a new message

* expect: recipient view should update in some way

------

from the server console can see this:

Translation API error ApiError: User Rate Limit Exceeded
    at new ApiError (/Users/carolchung/programming/projects/messenger_intl/server/node_modules/@google-cloud/common/build/src/util.js:59:15)
    at Util.parseHttpRespBody (/Users/carolchung/programming/projects/messenger_intl/server/node_modules/@google-cloud/common/build/src/util.js:194:38)
    at Util.handleResp (/Users/carolchung/programming/projects/messenger_intl/server/node_modules/@google-cloud/common/build/src/util.js:135:117)
    at /Users/carolchung/programming/projects/messenger_intl/server/node_modules/@google-cloud/common/build/src/util.js:434:22
    at onResponse (/Users/carolchung/programming/projects/messenger_intl/server/node_modules/retry-request/index.js:206:7)
    at /Users/carolchung/programming/projects/messenger_intl/server/node_modules/teeny-request/build/src/index.js:233:13
    at processTicksAndRejections (internal/process/task_queues.js:97:5) {
  code: 403,
  errors: [
    {
      message: 'User Rate Limit Exceeded',
      domain: 'usageLimits',
      reason: 'userRateLimitExceeded'
    }
  ],
  response: Gunzip {
    _writeState: Uint32Array(2) [ 16143, 0 ],
    _readableState: ReadableState {
      objectMode: false,
      highWaterMark: 16384,
      buffer: BufferList { head: null, tail: null, length: 0 },
      length: 0,
      pipes: [],
      flowing: true,
      ended: true,
      endEmitted: true,
      reading: false,
      sync: false,
      needReadable: false,
      emittedReadable: false,
      readableListening: false,
      resumeScheduled: false,
      errorEmitted: false,
      emitClose: true,
      autoDestroy: true,
      destroyed: true,
      errored: false,
      closed: true,
      closeEmitted: true,
      defaultEncoding: 'utf8',
      awaitDrainWriters: null,
      multiAwaitDrain: false,
      readingMore: false,
      decoder: null,
      encoding: null,
      [Symbol(kPaused)]: false
    },
    _events: [Object: null prototype] {
      prefinish: [Function: prefinish],
      error: [Array],
      data: [Function (anonymous)],
      end: [Function (anonymous)]
    },
    _eventsCount: 4,
    _maxListeners: undefined,
    _writableState: WritableState {
      objectMode: false,
      highWaterMark: 16384,
      finalCalled: false,
      needDrain: false,
      ending: true,
      ended: true,
      finished: true,
      destroyed: true,
      decodeStrings: true,
      defaultEncoding: 'utf8',
      length: 0,
      writing: false,
      corked: 0,
      sync: false,
      bufferProcessing: false,
      onwrite: [Function: bound onwrite],
      writecb: null,
      writelen: 0,
      afterWriteTickInfo: null,
      buffered: [],
      bufferedIndex: 0,
      allBuffers: true,
      allNoop: true,
      pendingcb: 0,
      prefinished: true,
      errorEmitted: false,
      emitClose: true,
      autoDestroy: true,
      errored: false,
      closed: true
    },
    allowHalfOpen: true,
    _transformState: {
      afterTransform: [Function: bound afterTransform],
      needTransform: false,
      transforming: false,
      writecb: null,
      writechunk: null,
      writeencoding: 'buffer'
    },
    bytesWritten: 141,
    _handle: null,
    _outBuffer: <Buffer 7b 0a 20 20 22 65 72 72 6f 72 22 3a 20 7b 0a 20 20 20 20 22 63 6f 64 65 22 3a 20 34 30 33 2c 0a 20 20 20 20 22 6d 65 73 73 61 67 65 22 3a 20 22 55 73 ... 16334 more bytes>,
    _outOffset: 241,
    _chunkSize: 16384,
    _defaultFlushFlag: 2,
    _finishFlushFlag: 2,
    _defaultFullFlushFlag: 3,
    _info: undefined,
    _level: -1,
    _strategy: 0,
    statusCode: 403,
    statusMessage: 'Forbidden',
    request: {
      agent: [Agent],
      headers: [Object],
      href: 'https://translation.googleapis.com/language/translate/v2/'
    },
    body: '{\n' +
      '  "error": {\n' +
      '    "code": 403,\n' +
      '    "message": "User Rate Limit Exceeded",\n' +
      '    "errors": [\n' +
      '      {\n' +
      '        "message": "User Rate Limit Exceeded",\n' +
      '        "domain": "usageLimits",\n' +
      '        "reason": "userRateLimitExceeded"\n' +
      '      }\n' +
      '    ]\n' +
      '  }\n' +
      '}\n',
    headers: {
      'alt-svc': 'h3=":443"; ma=2592000,h3-29=":443"; ma=2592000,h3-T051=":443"; ma=2592000,h3-Q050=":443"; ma=2592000,h3-Q046=":443"; ma=2592000,h3-Q043=":443"; ma=2592000,quic=":443"; ma=2592000; v="46,43"',
      'cache-control': 'private',
      'content-encoding': 'gzip',
      'content-type': 'application/json; charset=UTF-8',
      date: 'Fri, 23 Jul 2021 21:12:18 GMT',
      server: 'ESF',
      'transfer-encoding': 'chunked',
      vary: 'Origin, X-Origin, Referer',
      'x-content-type-options': 'nosniff',
      'x-frame-options': 'SAMEORIGIN',
      'x-xss-protection': '0'
    },
    toJSON: [Function: toJSON],
    [Symbol(kCapture)]: false,
    [Symbol(kError)]: null
  }
}

## diagnosis

* no errors show up in client network panel

* fairly certain that the cause is I was using a free trial for the translation service but double check it and see if it should still be free or not (?); either personal or lzwk5 account probably (look for any quota limits)

* issue is in /server/bin/www (socket.io server listener logic)

   * around line 73

## response

options include:

* (fast) comment out code to assume the situation is always same language chat and save that to the db automatically

   * requires workaround on demo to turn off displaying message in translated format

* (medium - CHOSEN) do a fast feature flag (global) using .env var file plus save new msg to db automatically

   * gitlab example using env vars: https://docs.gitlab.com/runner/configuration/feature-flags.html

   * eventually this would require updates to FE (see below notes)

   * server: `FF_MESSAGE_TRANSLATION`

   * client: `FF_CLIENT_MESSAGE_TRANSLATION`

   * client changes

      * registration view (Signup comp)

      * verify if there is any related logic to the form submission that needs to change; think should just be able to register all new users as english lang speakers to avoid API errors (custom_hooks/useForm)

      * chat, X-chat header, message, message display (kind of a decision whether to add conditions within existing components or define a custom component for the current default with FF off)

* (slow) do a more proper feature flag (requires using something like context and db?)

   * this would also require updates to FE (a lot of impact)

* FE impacts

   * registration (hide the language setting and also it should not be required)

   * in the right app header, should hide the toggle for language type control

   * there was a lot of logic on the FE chat view around which version of the chat text to render

   * probably have one component if the foreign language feature is supported and have another component if the foreign language is not supported; otherwise the conditions would probably get too messy internally

* upgrade service
   * figure out if I qualify automatically for free tier or can I start this without CC billing
   * it is not worthwhile for me to risk getting billed on the service bc it is used so seldom
