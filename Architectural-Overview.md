Livewire is a cross-platform text editor built on top of [Node.js](http://nodejs.org) and [Electron](http://electron.atom.io) and is composed of a series of modules (found in `app/modules`) that communicate via a messaging architecture. 

Livewire uses [postal.js](https://github.com/postaljs/postal.js) to facilitate the messaging capabilities. Each module collaborates with the rest of the application by publishing and/or subscribing to messages broadcast throughout the system. This keeps things simple and logic is encapsulated in appropriate areas.

Rather than employing an opinionated framework like Angular or libraries like Ember or React, Livewire uses jQuery in small doses inside modules only when necessary.