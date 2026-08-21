# ansible-haproxy

Ansible role that installs and configures HAProxy on CentOS, Debian, Ubuntu, and Alpine. See
[AGENTS.md](AGENTS.md) for how the role is structured and the commands that build and test it.

## Versions

**WARNING:** This README describes the `master` branch, which tracks the development of
version 2 and targets Ansible 2.x. This branch is under active development and includes
breaking changes.

The last release in the 1.x series is
[1.2.0](https://github.com/devops-coop/ansible-haproxy/tree/v1.2.0).

## Features

- Supports Alpine, CentOS, Debian, and Ubuntu.
- Installs HAProxy 1.5 from official repositories on Debian and Ubuntu.
- Installs the EPEL repository on CentOS.

## Role variables

- `haproxy_global` — global HAProxy settings.
- `haproxy_defaults` — default settings for frontends, backends, and listen proxies.
- `haproxy_resolvers` — a list of HAProxy resolvers.
- `haproxy_backends` — a list of HAProxy backends.
- `haproxy_frontends` — a list of HAProxy frontends.
- `haproxy_listen` — a list of listen proxies.
- `haproxy_userlists` — a list of HAProxy userlists (for HTTP basic auth ACLs).

See [`defaults/main.yml`](defaults/main.yml) for the full set of configurable defaults and
[`vars/default.yml`](vars/default.yml) for a commented reference of every option each section
template understands.

## Example

```yaml
- hosts: loadbalancers
  roles:
     - role: haproxy
       haproxy_global:
       - address: "/dev/log"
         facility: "local0"
         level: "info"
       haproxy_extra_global_options: |
         hard-stop-after 30s
       haproxy_frontends:
       - name: 'fe-mysupersite'
         ip: '123.123.123.120'
         port: '80'
         maxconn: '1000'
         default_backend: 'be-mysupersite'
       haproxy_backends:
       - name: 'be-mysupersite'
         description: 'mysupersite is really cool'
         servers:
           - name: 'be-mysupersite-01'
             ip: '192.168.1.100'
```

## Testing

The role ships Test Kitchen + serverspec scenarios. Run `bundle install` once, then
`bundle exec kitchen test` — see [AGENTS.md#commands](AGENTS.md#commands) for the individual
converge/verify/destroy steps.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

Apache v2
