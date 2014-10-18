# Roadmap

Short-term roadmap (as of October 2014)

## v0.1 series (unstable)

Hibari v0.1.x are very early releases after forking proprietary Gemini
Distributed Storage Service (GDSS). GDSS is a rock-solid key-value
store and it has been used in production in Tier 1 telecom sector
since 2010. However GDSS only has a native Erlang client and also
requires to write Erlang codes to perform basic system administration
tasks.

Hibari v0.1.x releases contain bug fixes, updates for recent
Erlang/OTP releases (R14 and R15), prototype implementations for
non-Erlang client APIs, and Linux shell scripts to perform some of the
basic system administration tasks.

These v0.1.x releases are considered **unstable**.

- **v0.1** - Released on July 13, 2010
  * First public, open source release of Hibari

- **v0.1.10** - Released on Feb 4, 2013
  * Minor bug fixes
  * Update for Erlang/OTP R15
  * Support for building on Ubuntu, including ARMv7 architecture
  * Remove S3 and JSON-RPC components from Hibari distribution (remove
    from the `repo` manifests.)  S3 and JSON-RPC will become separate
    projects and will use `rebar` to manage dependencies. (Hibari will
    continue using `repo`)


## v0.3 series (unstable)

Hibari v0.3 series will have some client API changes as well as having
scavenger (aka compaction) enhancement and new disk storage format for
optimal read performance and disk space efficiency. It will also
include support for latest Erlang/OTP releases and new platforms
such as FreeBSD and SmartOS.

These v0.3.x releases will be considered **unstable**.

- **v0.3.0** - Not Released (Early, 2015)
  * **New Client API - Server Side Copy and Rename**.
    (Link to [updated documentation](https://github.com/hibari/hibari-doc/blob/norton-server-rename/src/hibari/hibari-app-developer-guide.en.txt#L1876),
    Link to [GitHub issue](https://github.com/hibari/gdss-brick/issues/2))
  * **Client API changes - Server Side Timestamp**. brick_server will
    generate the timestamp for a key-value by default instead of
    client. In addition, return values from `add`, `replace`, and
    `set` operations will contain the generated timestamp.
    (Link to [updated documentation](https://github.com/hibari/hibari-doc/blob/norton-server-rename/src/hibari/hibari-app-developer-guide.en.txt#L1424),
    Link to [GitHub issue](https://github.com/hibari/gdss-client/issues/2))
  * **New storage format** for optimal read performance and space
    efficiency. The brick private hlogs are replaced by LevelDB
    (HyperLevelDB) based metadata DB. This eliminates the **checkpoint**
    process in the brick server, and also gives faster recovery from
    server restarting. The long-term log files for value blobs are
    replaced by brick-private new log format. The new format provides
    better read performance and better disk space efficiency.
    Link to [GitHub issue](https://github.com/hibari/gdss-brick/issues/17)
  * **Scavenger enhancements**. The long-term log files for value
    blobs are now brick-private rather than shared by all bricks on
    the server. This will give faster scavenger (aka compaction)
    process, and also makes it easier to relocate a brick from a
    server to another.
  * Introduce [Basho Lager](https://github.com/basho/lager) for
    **more traditional logging** that plays nicely with UNIX logging
    tools like `logrotate` and `syslog`.
  * **DTrace/SystemTap** tracepoints to examine database latency in
    production
  * Support for building and running on **FreeBSD** (armed with ZFS
    and DTrace)
  * Support for building and running on **Joyent SmartOS** (an illumos
    based Solaris variant armed with ZFS, DTrace, Zones and KVM)
  * Update for **Erlang/OTP R16 and 17**. (Server has dropped support
    for older Erlang/OTP releases.) 

- **v0.3.1** - Not Released
  * The latest external libraries (ubf and ubf-thrift)
  * Sample codes for Erlang native client (`brick_simple`)
  * **Basho Bench driver**


## v0.5 series (unstable)

Hibari v0.5 series will have a complete Thrift API for non-Erlang
clients.

These v0.5.x releases will be considered **unstable**.

- **v0.5** - Not Released
  * **A complete Thrift API** (`do`, `get_many`, and `testset` flag
    for `set` and `replace`)
  * More `hibari` and `hibari-admin` commands (e.g. control and
    monitor scavenger)
  * Delete table operation, which is missing in earlier series
  * Server-side counter


## v0.6 series (stable)

Hibari v0.6 series will be considered **stable**. These releases will
have source code package and Chef cookbooks for easier build and
deployment. They will also have major documentation updates and more
test cases.

- **v0.6** - Net Released
  * **Source code package.** Application developers can build Hibari
    without `repo` by using this package. (Hibari developers will
    continue using `repo`.)
  * **Documentation rework**
  * More sample codes
  * Cookbook for Opscode Chef for automated single-node and multi-node
    deployments
  * More QuickCheck and EUnit test cases


## Unscheduled Features

- MapReduce (mruby? or lua?)
- SNMP support
- Big writes/reads (`append` to a value and `partial_read` from a value)
- Multi-datacenter deployment