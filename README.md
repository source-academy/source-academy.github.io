# source-academy.github.io

The old address of Source Academy. It now only redirects to <https://sourceacademy.org>.

Documentation: <https://docs.sourceacademy.org>.

## What is in this repository

- `index.html` and `404.html` redirect visits to <https://sourceacademy.org>.
- `source/index.html` and `404.html` redirect `/source/`, the old address of the documentation, to <https://docs.sourceacademy.org>.
- `service-worker.js` unregisters the service workers that earlier versions of the site installed in visitors' browsers, so that they stop serving stale pages.

There is no build step and nothing to install.

## Where the real code is

The application lives in [source-academy/frontend](https://github.com/source-academy/frontend), and its built output is published in [source-academy/sourceacademy.org](https://github.com/source-academy/sourceacademy.org). The organisation overview is at <https://github.com/source-academy>.

## Maintenance

Kept on purpose: it is the old address of Source Academy, and it must keep redirecting visitors to <https://sourceacademy.org>.

Maintained by the organisation owners of Source Academy. Who works on Source Academy: <https://sourceacademy.org/contributors>. To report a problem, open an issue in this repository.
