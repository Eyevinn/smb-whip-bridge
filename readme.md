<h1 align="center">
  SMB WHIP Bridge
</h1>

<div align="center">
  Provides a WHIP endpoint for Symphony Media Bridge SFU
</div>

<div align="center">
<br />

[![PRs welcome](https://img.shields.io/badge/PRs-welcome-ff69b4.svg?style=flat-square)](https://github.com/eyevinn/{{repo-name}}/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22)
[![made with hearth by Eyevinn](https://img.shields.io/badge/made%20with%20%E2%99%A5%20by-Eyevinn-59cbe8.svg?style=flat-square)](https://github.com/eyevinn)
[![Slack](http://slack.streamingtech.se/badge.svg)](http://slack.streamingtech.se)

[![Badge OSC](https://img.shields.io/badge/Evaluate-24243B?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iMjQiIGhlaWdodD0iMjQiIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPGNpcmNsZSBjeD0iMTIiIGN5PSIxMiIgcj0iMTIiIGZpbGw9InVybCgjcGFpbnQwX2xpbmVhcl8yODIxXzMxNjcyKSIvPgo8Y2lyY2xlIGN4PSIxMiIgY3k9IjEyIiByPSI3IiBzdHJva2U9ImJsYWNrIiBzdHJva2Utd2lkdGg9IjIiLz4KPGRlZnM%2BCjxsaW5lYXJHcmFkaWVudCBpZD0icGFpbnQwX2xpbmVhcl8yODIxXzMxNjcyIiB4MT0iMTIiIHkxPSIwIiB4Mj0iMTIiIHkyPSIyNCIgZ3JhZGllbnRVbml0cz0idXNlclNwYWNlT25Vc2UiPgo8c3RvcCBzdG9wLWNvbG9yPSIjQzE4M0ZGIi8%2BCjxzdG9wIG9mZnNldD0iMSIgc3RvcC1jb2xvcj0iIzREQzlGRiIvPgo8L2xpbmVhckdyYWRpZW50Pgo8L2RlZnM%2BCjwvc3ZnPgo%3D)](https://www.liivo.ai/service/eyevinn-smb-whip-bridge.html)

</div>

This service provides a WHIP endpoint (WebRTC HTTP Ingestion Protocol) for a Symphony Media Bridge SFU. With this service you can use any WHIP compatible client push a media stream to a Sympony Media Bridge instance.

## Requirements

- NodeJs ^22.23.4 or >=24.22.1
- A Symphony Media Bridge SFU instance running

## Installation / Usage

Install dependencies

```
% npm install
```

```
% export SMB_URL=<URL to Symphony Media Bridge>
% export SMB_API_KEY=<API key for Symphony Media Bridge API>
% npm start
```

The WHIP endpoint is now available at `http://localhost:8000/api/v2/whip/sfu-broadcaster` and you can use a WHIP compatible client to establish a media stream to the Symphony Media Bridge.

To try this out you can use the WHIP web client available [here](https://web.whip.eyevinn.technology/?endpoint=http%3A%2F%2Flocalhost%3A8000%2Fapi%2Fv2%2Fwhip%2Fsfu-broadcaster).

If you want to protect the WHIP endpoint with an API key you can add the environment variable `API_KEY` with the key you wish to require.

### Healthcheck

A healthcheck endpoint runs on a dedicated port (separate from the WHIP endpoint port) so that container orchestrators and load balancers can probe service liveness. It responds with `200 OK` on:

```
GET http://localhost:8081/
```

The port defaults to `8081` and can be overridden with the `HEALTHCHECK_PORT` environment variable. The healthcheck listens on all interfaces (`0.0.0.0`) so it is reachable from outside the container.

```
% export HEALTHCHECK_PORT=8081
% npm start
% curl -v http://localhost:8081/
```

### WHEP Playback Endpoint

To register ingested streams for playback using the [Eyevinn WHEP Playback Endpoint](https://github.com/Eyevinn/wrtc-egress) you enter the URL to the WHEP endpoint service as an additional environment variable (in addition to above).

```
% export WHEP_ENDPOINT_URL=<URL to WHEP endpoint service>
% npm start
```

## Development

Start a local Symphony instance using a Docker image we provide for development and testing.

```
% docker run --rm \
  -e HTTP_PORT=8280 \
  -e UDP_PORT=12000 \
  -e API_KEY=dev \
  -e IPV4_ADDR=127.0.0.1 \
  -p 8280:8280 \
  -p 12000:12000/udp \
  eyevinntechnology/wrtc-sfu
```

```
% SMB_URL=http://localhost:8280 SMB_API_KEY=dev npm run dev
```

When a WHIP connection is established you can verify that with the following API call to the local SFU.

```
% curl -v -H 'X-APIKey: dev' http://localhost:8280/conferences/<conferenceId>/ingest
```

To list available conferences you can run the following curl command.

```
% curl -v -H 'X-APIKey: dev' http://localhost:8280/conferences/
```

## Contributing

See [CONTRIBUTING](CONTRIBUTING.md)

## License

This project is licensed under the MIT License, see [LICENSE](LICENSE).

# Support

Join our [community on Slack](http://slack.streamingtech.se) where you can post any questions regarding any of our open source projects. Eyevinn's consulting business can also offer you:

- Further development of this component
- Customization and integration of this component into your platform
- Support and maintenance agreement

Contact [sales@eyevinn.se](mailto:sales@eyevinn.se) if you are interested.

# About Eyevinn Technology

[Eyevinn Technology](https://www.eyevinntechnology.se) is an independent consultant firm specialized in video and streaming. Independent in a way that we are not commercially tied to any platform or technology vendor. As our way to innovate and push the industry forward we develop proof-of-concepts and tools. The things we learn and the code we write we share with the industry in [blogs](https://dev.to/video) and by open sourcing the code we have written.

Want to know more about Eyevinn and how it is to work here. Contact us at work@eyevinn.se!
