# Self-Hosting Prologue using Docker

**Note:** There are two main ways to host Prologue. My personal favorite (and the easiest for most people) is running it on a traditional web server. This makes it simple for the people you care about to find and use — just share the URL. Prologue works with almost any standard shared hosting account or VPS. If you'd like to run Prologue that way, please refer to [this article](https://github.com/michaelstaake/Prologue/wiki/Quick-Start-Guide-(Web-Hosting-or-Web-Server))

That said, Docker is also a great way to run Prologue and gives you a lot of flexibility on where to host it. Whether you're running the container on your server alongside other services, in your homelab, or on your personal computer for testing or development purposes, it's easy to get started with Docker.

Simply download the latest release, put it wherever it needs to be on your system, and run the typical Docker compose command:

``docker compose up -d``

To shut down the service, as with any other Docker container, you would run:

``docker compose down``