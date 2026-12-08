# Changelog

## 1.8.0
New inspection **Unknown variable**:
- Since Puppet 8 (and OpenVox), `strict_variables` is on by default, so a reference to a variable that doesn't exist
  fails the whole catalog instead of evaluating to `undef`. The inspection reports plain `$name` references and
  `"${name}"` / `"$name"` interpolations that aren't a parameter or assignment of an enclosing lambda, class, defined
  type, plan or function (including inherited classes), a fact, or a top-scope/node variable of the project. Typos get a
  "did you mean" quick fix.
- Custom facts from `lib/facter` and `facts.d` in the project are recognized, and `defined('$x') ? { true => $x }`
  guards are respected. Variables your ENC sets (e.g. Foreman parameters) can be ignored with a quick fix or listed in the inspection settings.
  Not checked: `$::x`, qualified names, Bolt `apply` blocks, EPP templates without a parameter tag, classes whose parent
  class isn't in the project.
- Tested on about 8,500 manifests, functions, plans and templates from 89 public repositories: no reports in 73 Forge
  modules (they test with strict mode), and real bugs in large control repositories, e.g. a misspelled `$try__sleep`
  and `"${org}"` instead of `"${config::org}"`.
- Fix: a line starting with `[` (e.g. `[$host, $port] = split($x, ':')`) is a new statement, not an index into the
  previous line's value.

## 1.7.1
Faster in large projects:
- Classes, defined types, functions and type aliases are found through an index instead of walking every manifest of the
  project after each change. In a control repository with 3,250 manifests (Wikimedia operations-puppet), the first
  highlighting of a file went from 2.9 s to 0.9 s, re-highlighting after an edit in another file from 360 ms to 150 ms,
  and memory use dropped by about a third (measured in a test environment; your numbers will differ).
- Project-wide Hiera data (keys, `lookup()` calls, `lookup_options`, type aliases) is no longer rebuilt on edits that
  can't affect it.
- No change in what is reported: the same findings as 1.7.0 on 3,250 manifests, functions and plans.

## 1.7.0
Hiera values are checked against the data type of the class parameter they set:
- New warning when a value in Hiera data can't match the type of the class parameter it sets by automatic parameter
  lookup. Puppet doesn't convert these values and fails the whole catalog ("parameter 'port' expects a String value,
  got Integer"), often only on the few nodes that use that hierarchy level. Examples: `8080` (an Integer in YAML) for a
  `String`, `'true'` (a String) for a `Boolean`, a single value for an `Array`, `70000` for `Stdlib::Port`, `running`
  for `Enum['present', 'absent']`, an element of the wrong type inside an array or hash, a key a `Struct` doesn't
  allow. Type aliases from the project's `types/` directories are resolved.
- Quick fixes: quote the value, remove the quotes, wrap a single value in a list (offered only when the result
  matches the type).
- Only certain mismatches are reported. `%{alias()}`, YAML values whose type isn't obvious (`0755`, `1_000`, dates),
  `Sensitive`, aliases that aren't in the project, keys with `convert_to`/`knockout_prefix` lookup options and
  parameters passed by `class { 'x': ... }` declarations are skipped.
- Tested on 1,649 Hiera data files with 7,000 values for typed class parameters (Wikimedia operations-puppet, GOV.UK,
  example42 psick and 18 Vox Pupuli, Puppetlabs and Foreman modules): 3 reports, all real mismatches.

## 1.6.3
Tested on three large control repositories (Wikimedia operations-puppet, GOV.UK govuk-puppet, Mozilla build-puppet:
4,700 manifests, functions and templates). Fixed:
- `cron`, `mount`, `host`, `ssh_authorized_key`, `yumrepo`, `augeas` and the other types shipped inside
  puppet-agent / openvox-agent were reported as "Cannot find defined type" when the project also has a module of the
  same name.
- `name => ...` on built-in types (e.g. `exec { 'x': name => $cmd }`) was reported as an unknown attribute; Puppet
  accepts `name` for every type (it sets the namevar).
- Bare words with hyphens (`monitoring_docs_url(some-page-anchor)`, `case $host { web-01: ... }`) were parse errors;
  Puppet reads them as one word.

## 1.6.2
Puppet-language functions and type aliases (`functions/*.pp`, `types/*.pp`) are now part of the test corpus
(963 files from 47 repositories incl. Wikimedia operations-puppet: 0 parse errors). Fixed:
- Hash entries without braces in type parameters (`Struct['title' => String, Optional['x'] => Integer]`) were parse
  errors.
- `return { status => $s }` (a call with a hash literal) was parsed as a resource.
- A resource as a value (`$rsc = concat { $path: ... }`, as in functions returning `Type[Concat]`) was a parse error.
- Regular expressions spanning several lines (`Pattern[/(?x: ... )/]`) were not recognised; Puppet allows them.
- `environment`, `site`, `unit`, `application` and similar words were treated as keywords in values such as
  `Enum[environment, site]`; Puppet 8 / OpenVox read them as plain names.
- A method call on a selector (`$x ? { ... }.split(/\s+/)`), hash entries without braces in arrays
  (`[aliases => [...], route => {...}]`), `type`/`function` as array values and a comma right after a resource title
  (`$dir:, ensure => directory`) were parse errors.
- If a project contains two copies of a module (e.g. a vendored module and a fork in `site/`), "Unknown attribute"
  checked against one copy picked at random; an attribute is now only reported if no copy declares it.
- Incremental highlighting no longer restarts at a division `/`, which could briefly mis-highlight it as a regex.

## 1.6.1
- Fixed: `apply($targets) { ... }` blocks in Bolt plans (also with `_catch_errors`/`_noop` options, as a value or
  inside `return()`) were parse errors that turned the rest of the plan red.
- Fixed: variables assigned inside a lambda body (`parallelize($t) |$target| { $fqdn = run_command(...) }`) were
  reported as legacy facts.
- Fixed: `1.each |$i| { }` was lexed as one number.
- Plans in `plans/` directories are now part of the test corpus (Bolt, peadm, pe_xl, provision: 296 plans, 0 false
  errors).
- New: if the plugin causes an IDE error, the error dialog offers **Report on GitHub (opens browser)**: a pre-filled
  issue you can read and edit before submitting. The plugin itself sends nothing (see PRIVACY.md).

## 1.6.0
hiera.yaml support (the rules follow Puppet's / OpenVox's own Hiera loader):
- Errors for what makes Puppet reject a Hiera 5 `hiera.yaml`, so that every lookup of the environment or module fails:
  unknown keys at the top level, in `defaults` and in hierarchy levels (with a "did you mean" fix), `version: "5"` as a
  string, levels without `name`, duplicate names, no data provider function, more than one of
  `data_hash`/`lookup_key`/`data_dig`, more than one of `path`/`paths`/`glob`/`globs`/`uri`/`uris`/`mapped_paths`, a
  string where a list is required, `data_hash: eyaml_lookup_key`, `data_hash: yaml`, `hiera3_backend: yaml`, reserved
  options (`path`, `uri`), `%{lookup('…')}` in hiera.yaml, version 3 next to a module's `metadata.json` or an
  environment's `environment.conf`/`Puppetfile`, and `default_hierarchy` in an environment. Elsewhere, version 3 and 4
  configs are reported as deprecated.
- Warning for legacy facts in `%{...}` interpolations of hiera.yaml and Hiera data (`%{::osfamily}`, `%{fqdn}`,
  `%{facts.operatingsystem}`): since Puppet 8 they are empty, so a level such as `os/%{::osfamily}.yaml` silently never
  matches. One-click fix to the structured fact.
- Errors for unknown interpolation methods (`%{lookups('x')}`) and `alias` inside a longer string; warning for
  `%{lookup(x)}` without quotes.
- Weak warning for a `path` whose data file doesn't exist while a similar one does (`common.yml` vs `common.yaml`).
- Completion of hiera.yaml keys and built-in backend functions; Ctrl+click from a `path`/`paths` entry to the data file.

## 1.5.0
hiera-eyaml support:
- `*.eyaml` files open as YAML and count as Hiera data (keys link to class parameters, complete and are checked).
- Long `ENC[PKCS7,...]` values (single-line and block style) fold to `ENC[PKCS7,…]`, collapsed by default.
- Error for encrypted values Hiera's eyaml backend won't decrypt and passes to Puppet as text: missing `]`, characters
  outside base64, empty values, PKCS7 ciphertexts that are truncated (checked against the PKCS7 structure, no key
  needed). The rules follow hiera-eyaml's own parser.
- Error for decrypted `DEC::PKCS7[...]!` / `DEC(1)::PKCS7[...]!` blocks left in a data file.
- Warning when a data file has `ENC[...]` values but the Hiera 5 `hiera.yaml` above it reads it only with
  `data_hash: yaml_data`; paths, globs and `%{...}` interpolations are matched, test configs under spec/ are ignored.
- Weak warning for secret-looking keys (`*password`, `*token`, `*api_key`, ...) with plain-text values in `*.eyaml` files.

## 1.4.0
Puppetfile support (r10k, Code Manager, g10k, librarian-puppet):
- Files named `Puppetfile` get highlighting, commenting, brace matching and a structure view listing every module with
  its type and version or ref.
- Completion of module options (`:git`, `:tag`, `:branch`, `:default_branch`, `:install_path`, ...) in the file's own
  style (`:git =>` or `git:`), of `:type` values, `:control_branch` and `:latest`; quick documentation for options and
  declarations.
- Ctrl+click on a module name opens its deployed directory (`moduledir`, `:install_path`), or its Puppet Forge page
  when it isn't deployed.
- Checks based on what r10k actually does: duplicate module names (r10k rejects the whole file, also for `a-apache` and
  `b-apache`), invalid module names, Forge modules without owner, invalid Forge versions and version ranges, options
  without a source, unknown `:type`, unknown options (r10k ignores them silently, so `:brnach` deploys the wrong branch;
  "did you mean" fix), conflicting `:tag`/`:branch`/`:ref`, Git modules without a ref (r10k 4+), and `git://github.com`
  URLs (fix to https). In librarian-puppet projects (Puppetfile.lock) ranges and refless Git modules are accepted.
- Ruby code in Puppetfiles (variables, loops, interpolation) is tolerated and never reported as an error. Tested on 16
  real Puppetfiles with 618 modules (Jenkins, SIMP, OpenStack, Foreman, LSST, Compute Canada, example42, GOV.UK) and
  the r10k and g10k test suites.

## 1.3.0
Reformat Code for manifests (Code | Reformat Code, Ctrl+Alt+L, also for a selection):
- Indentation by nesting: 2 spaces per level (or the step the file already uses), attributes below a title on its own
  line one level deeper, closing brackets back at the opening line's indentation. Code that indents one level per
  bracket (`create_resources('x', {`) keeps that style.
- `=>` arrows in resource bodies (and the hashes and selectors nested in them) are aligned one space past the longest
  key, which is what puppet-lint's arrow_alignment check expects. Blocks with several entries on one line are left alone.
- Trailing whitespace is removed. Continuation lines keep their position relative to the statement, comments in the
  first column stay there, and strings, heredocs and multi-line comments are never changed. Only whitespace is changed.
- Tested on 974 manifests from 22 lint-clean modules (puppetlabs, voxpupuli, theforeman): apart from trailing
  whitespace, it changed 13 of 65,000 lines.

## 1.2.1
OpenVox 9.5 support: resource type and fact data now also covers OpenVox (the community fork of Puppet), so code written
for OpenVox 9.5 is no longer flagged. The new `package` parameter `environment` is known (completion and docs mark it as
OpenVox-only), and the new `networking.interfaces.<interface>` facts (`description`, `flags`, `groups`, `rdomain`) are completed.

## 1.2.0
Hiera data support (YAML files under `data/` or `hieradata/`; uses the bundled YAML plugin):
- Keys like `ntp::servers` or `profile::web::port` link to the class and the parameter they set by automatic parameter
  lookup: Ctrl+click goes to the parameter, Find Usages on a parameter lists the data files that set it, and renaming a
  parameter renames the keys.
- New inspection: a key for a class in your project that has no such parameter (typo, removed or renamed parameter) is
  flagged, because Puppet silently ignores it. Includes a "did you mean" fix. Keys read with `lookup()`/`hiera()` in your
  code or with `%{alias('...')}` in data are not flagged; classes that aren't in the project are never flagged.
- Completion of `class::parameter` keys at the top level of data files, and of data keys and parameters inside `lookup('...')`.
- `lookup('key')` jumps to the key in all data files (or to the class parameter when no data sets it).

## 1.1.0
EPP template support (`*.epp`):
- Highlighting of template tags and of the Puppet code inside them.
- The code of all tags is parsed as one Puppet program, like Puppet does, so blocks spanning several tags
  (`<% $list.each |$x| { -%> ... <% } -%>`, `if`/`elsif`/`else`, `case`) work.
- Legacy facts (`<%= $::fqdn %>`, `$facts['osfamily']`) are flagged with the one-click Puppet 8 fix, as in manifests.
- Template parameters: go to declaration, find usages, completion.
- Errors for unclosed tags and a parameter tag that is not at the start of the template.
- Comment with block comment in template text inserts `<%# %>`.

Manifest fixes (found in 13 more modules, now tested on ~1,000 manifests and 260 templates from 51 modules):
- `Resource['type'] { $title: ... }` declarations and resource declarations inside arrays (`-> [ foo { 'a': }, bar { 'b': } ]`) parse correctly.
- `file` `target` accepts any link target (was wrongly limited to `notlink`).

## 1.0.1
Parser and inspection fixes found by testing against ~790 manifests from 38 popular Puppet modules:
- `if`/`unless`/`case` used as values no longer cause parse errors.
- Function calls with a trailing hash without braces (`epp('t.epp', key => $v)`) parse correctly.
- Keywords as hash keys (`{ environment => ... }`) are accepted.
- Resource overrides (`File['x'] { notify +> ... }`) and capitalized declarations (`Exec { 'title': ... }`) are parsed and checked.
- Custom types written in Ruby (`lib/puppet/type/*.rb`, e.g. archive, firewall, vcsrepo) are no longer reported as missing defined types.
- Clearer message for `file` `ensure` values that Puppet treats as a symlink target; `ensure => false` is accepted.

## 1.0.0
First release: Puppet/OpenVox manifest highlighting, Puppet 8 legacy-fact inspection with quick fix, completion (types, attributes, values, functions, classes, facts), cross-file navigation, inspections, quick documentation.
