<h1 align="center">NetPractice</h1>

<p align="center"><b><i>A browser-based networking exercise from the 42 curriculum.</i></b></p>

<p align="center"><a href="https://riceset.github.io/NetPractice/"><img src="docs/assets/exercise.jpg" width="760" alt="A live NetPractice exercise showing hosts, routers, routes and connectivity goals"></a></p>

<p align="center"><a href="https://riceset.github.io/NetPractice/">Open the practice interface</a></p>

## What you'll practice

- IPv4 addresses and subnet masks
- Routing tables and default gateways
- Connectivity between hosts across multiple networks

The interface contains ten training levels. Edit the configuration fields and use **Check again** to validate the connectivity goals. The screenshot is from the hosted exercise, not a real network.

## Run locally

The interface is a static website. Clone the repository and open `index.html` in a browser, or serve it locally:

```sh
git clone https://github.com/riceset/NetPractice.git
cd NetPractice
python3 -m http.server 8000
```

Visit `http://localhost:8000` to get started.

## Credits

The NetPractice exercises and interface are part of the 42 curriculum. This repository hosts a copy for practice; it is not an original network simulator.
