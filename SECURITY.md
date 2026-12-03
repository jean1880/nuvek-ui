# Security policy

## Supported versions

Only the latest release (and `master`) receives security fixes.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub's
[private vulnerability reporting](https://github.com/jean1880/nuvek-ui/security/advisories/new),
not in a public issue. Only the maintainers see the report.

Include the version, the steps to reproduce and the impact you expect. Leave out real secrets,
tokens and hostnames: a placeholder shows the problem just as well.

You should get an acknowledgement within a week. Once a fix is released, the advisory is published
with credit to the reporter unless you prefer otherwise.

## Scope

@nuvek/ui is a component library: it renders what the consuming app gives it. Of particular
interest:

- a component that renders a prop or slot value as HTML (`v-html`, `innerHTML`) and so allows
  script injection;
- a link or URL prop that accepts a `javascript:` URL;
- a dialog or menu that leaves focus or content reachable behind it in a way that exposes data the
  app meant to hide.

Vulnerabilities in Reka UI, Vue or Tailwind themselves belong with those projects.
