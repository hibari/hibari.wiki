## Welcome to Hibari

Hibari is a production-ready, distributed, key-value, big-data
store (NOSQL database).  Hibari uses chain replication for strong
consistency, high-availability, and durability. Hibari has excellent
performance especially for read and large value operations.


## News

- Apr 5, 2015 (Planned) - **Hibari v0.1.11 Released**. [Release Notes](https://github.com/hibari/hibari/blob/master/relnotes/v0.1.11.txt)
  * Update for Erlang/OTP 17 and R16. (Note: Erlang/OTP releases prior
    to R16 are no longer supported)
  * Update external libraries such as UBF to the latest versions
  * Enhanced client API: server side rename and server side timestamp
  * New logging format. Introduce Basho Lager for more traditional
    logging that plays nicely with UNIX logging tools like logrotate and
    syslog
- Feb 4, 2013 - **Hibari v0.1.10 Released**. [Release Notes](https://github.com/hibari/hibari/blob/master/relnotes/v0.1.10.txt)
  * A bug fix in Python EBF Client
  * Update for Erlang/OTP R15
  * Support for building on Ubuntu, including ARMv7 architecture
  * Remove S3 and JSON-RPC components from Hibari distribution. They
    will become separate projects  
- [**Older News**](https://github.com/hibari/hibari/wiki/Hot-News)


## Quick Start

Please read **Getting Started** section of Hibari Application
Developer Guide.

- [English Version](http://hibari.github.com/hibari-doc/hibari-app-developer-guide.en.html#getting-started)
- [Japanese Version](http://hibari.github.com/hibari-doc/hibari-app-developer-guide.ja.html#getting-started)


## Hibari Documentation

- [English Version](http://hibari.github.com/hibari-doc/)
- [Japanese Version](http://hibari.github.com/hibari-doc/)

They are a bit **outdated** -- sorry, but documentation rework is
planned for Hibari v0.6.


## Mailing Lists

- [Google Group **hibaridb-users** for English Speakers](http://groups.google.com/forum/#!forum/hibaridb-users)
- [Google Group **hibaridb-users-ja** for Japanese Speakers](http://groups.google.com/forum/#!forum/hibaridb-users-ja)


## Hibari Clients

As of Hibari v0.1 (since year 2010), only the native Erlang client is
used in production. All other client APIs (Thrift, JSON-RPC, UBF, and
S3) are still in proof of concept stage and only implement basic
operations.

If you need a client library for other programming language, please
feel free to post a request at the
[Hibari mailing list](http://groups.google.com/forum/#!forum/hibaridb-users).


## Supported Platforms

Hibari is written in pure Erlang/OTP and runs on many Unix/Linux
platforms.

Please see
the [**Supported Platforms**](https://github.com/hibari/hibari/wiki/Supported-Platforms)
page in Hibari Wiki for details.


## Roadmap

Please see
the [**Roadmap**](https://github.com/hibari/hibari/wiki/Roadmap) page
in Hibari Wiki for the planned features for Hibari v0.3, v0.5, and v0.6.


## License

```
Copyright (c) 2005-2015 Hibari developers.  All rights reserved.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```


### Note for License

Hibari has decided to display "Hibari developers" as the copyright
holder name in the source code files and manuals. Actual copyright
holder names (contributors) will be listed in the AUTHORS file.
