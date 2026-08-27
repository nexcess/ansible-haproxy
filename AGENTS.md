# ansible-haproxy

Ansible role that installs and configures HAProxy on CentOS, Debian, Ubuntu, and Alpine.

## Architecture in a paragraph

The role exists so a playbook can describe HAProxy's config as data (frontends, backends,
listen blocks, resolvers, userlists) instead of hand-written `haproxy.cfg`. `tasks/main.yml`
runs `install.yml` then `configure.yml`. Install handles per-distro package setup: EPEL on
CentOS/RHEL, backports repos on Debian squeeze/wheezy/jessie, the `vbernat/haproxy-1.5` PPA on
Ubuntu. Configure renders each section (`haproxy_resolvers`, `haproxy_frontends`,
`haproxy_backends`, `haproxy_listen`, `haproxy_userlists`) to its own `*.d/` fragment directory
via the templates in `templates/`, deletes fragments no longer named in the corresponding
variable, then uses Ansible's `assemble` module to concatenate all fragments into one
`haproxy.cfg`, validated with `haproxy -c -f` before the restart handler fires. Config file
changes — not template execution — are what trigger a restart, which is what keeps re-runs
idempotent. The role has no Galaxy dependencies (`meta/main.yml`).

## File map

```
defaults/
  main.yml              # Public role variables: haproxy_global, haproxy_defaults, haproxy_frontends, etc.
filter_plugins/
  haproxy_flatten.py     # Jinja filter: flattens nested dicts to dotted keys for template use
handlers/
  main.yml               # "restart haproxy", notified only when the assembled config changes
meta/
  main.yml                # Galaxy metadata: supported platforms, no role dependencies
tasks/
  main.yml                 # Entry point: install.yml, then configure.yml when haproxy_manage_config
  install.yml               # Per-distro repo setup and package install
  configure.yml              # Renders, assembles, validates, and (on change) restarts haproxy.cfg
templates/
  _macros.j2                 # Jinja macros for http_request/http_response rules, imported by frontend.cfg and backend.cfg only
  global.cfg, defaults.cfg   # Templates for the global/defaults sections
  frontend.cfg, backend.cfg, listen.cfg, resolvers.cfg, userlist.cfg  # One template per HAProxy config section
  epel.repo                   # EPEL yum repo definition used on CentOS/RHEL
test/integration/default/
  default.yml                 # Test Kitchen playbook: exercises the role with a sample frontend/backend
  serverspec/                  # Asserts the haproxy service is enabled and running
vars/
  main.yml                    # Auto-loaded by Ansible; sets only `empty: true` — the rest is a commented-out reference of every available option, not live config
  default.yml                  # The live config: loaded by install.yml's with_first_found, defines the `_haproxy_*` values defaults/main.yml consumes
.kitchen.yml, Gemfile, Gemfile.lock, .ruby-version  # Test Kitchen + serverspec toolchain and its pinned Ruby/gem versions
.bumpversion.cfg            # Release version/tag bump config
Makefile                     # Regenerates AUTHORS from git history
```

## Commands

No CI pipeline is configured for this repo (no `.github/workflows`, `.travis.yml`, or
`.gitlab-ci.yml`) and no lint config is present (no `.ansible-lint` or `.yamllint`) — the
commands below are the only checks that exist, and they run locally.

```bash
# Install the Ruby test toolchain (test-kitchen, kitchen-ansible, kitchen-vagrant, serverspec)
bundle install

# Full test cycle: boot the Vagrant boxes in .kitchen.yml, converge, run serverspec, destroy
bundle exec kitchen test

# Individual steps, useful while iterating
bundle exec kitchen converge
bundle exec kitchen verify
bundle exec kitchen destroy

# Regenerate AUTHORS from git history
make AUTHORS
```

## Conventions

- `vars/default.yml` is the live config: it's loaded by `tasks/install.yml`'s
  `with_first_found` (tried after `{{ ansible_distribution }}.yml` / `{{ ansible_os_family }}.yml`,
  neither of which exists today, so `default.yml` is always what loads) and defines the
  internal `_haproxy_*` values (`_haproxy_etc_prefix`, `_haproxy_config_dir`,
  `_haproxy_config_file`, `_haproxy_package_name`, `_haproxy_extra_packages`) that
  `defaults/main.yml` references. `vars/main.yml`, by contrast, is auto-loaded by Ansible's
  role variable precedence but intentionally sets only `empty: true` — the rest of the file
  is a commented-out reference of every variable the templates understand, not active config.
  Add a `<Distribution>.yml` file in `vars/` if a distro ever needs its own package name or
  paths.
- Section variables (`haproxy_frontends`, `haproxy_backends`, `haproxy_listen`,
  `haproxy_resolvers`, `haproxy_userlists`) are each rendered to their own fragment directory,
  and `configure.yml` deletes any fragment file whose name no longer matches an entry in the
  variable — removing an item from the list removes its config on the next run.
- The role does not elevate privileges itself; set `become` at the playbook level (see
  `CHANGELOG.md`).

## See also

- [README.md](README.md) — usage and example playbook
- [CHANGELOG.md](CHANGELOG.md) — release history and the current stable version
