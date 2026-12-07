# www.opynsim.eu

> Source code behind www.opynsim.eu

www.opynsim.eu is a static landing page generated using [Hugo](https://gohugo.io/).
The intent is to have a central website that showcases OPynSim, points to the
project's outputs, and clearly identifies stakeholders/contributors.


## Development Environment Setup

This repo includes all necessary source code (html, templates, CSS, fonts), but
the source code includes [Sass](https://sass-lang.com/) files. Hugo bundles a
Sass compiler, **but only if you install `hugo_extended`**.

To install hugo:

- Go to Hugo's prebuilt binaries release page:
  https://github.com/gohugoio/hugo/releases/latest

- Download and install the `hugo_extended` latest release that's appropriate
  for your platform. This guide was written against
  `v0.147.5-7766fc62416ff95ed7768c19947ac0fcd96444cc+extended`.

- After installation, you should have a `hugo` command available in your
  command line (platform-specific).

To deploy the website, you'll need appropriate credentials (private, ask
maintainers). You will then need to configure your ssh client appropriately,
e.g.:

```ini
# ~/.ssh/config
Host www.opynsim.eu
	HostName www.opynsim.eu
	User root
	IdentityFile ~/.ssh/id_GET-THIS-FROM-MAINTAINERS
```

## Building

```bash
cd www.opynsim.eu/
hugo        # Build assets to `public/`
hugo build  # Long form of the above
hugo serve  # Run a live server (handy for development).
```

## Deploying

This assumes you have ssh credentials set up for `www.opynsim.eu` (described
above):

```bash
./scripts/deploy.sh
```

