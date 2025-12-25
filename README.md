# Run your coding agent API traffic trough a proxy


```bash
docker compose up -d
```

Look at the container logs and open the link with the auth token.

Then:

```bash
cd Projects/project1
export HTTP_PROXY=http://localhost:8080
export HTTPS_PROXY=http://localhost:8080
export NODE_EXTRA_CA_CERTS=/home/martin/Projects/mitmproxy/mitm-data/mitmproxy-ca-cert.pem
claude
# ...
unset HTTP_PROXY
unset HTTPS_PROXY
unset NODE_EXTRA_CA_CERTS
```

A Claude [thread](https://claude.ai/chat/1cbcbbf9-7a55-4712-8862-8ffb2649b600)

Also see [llm-inspector](https://www.piwheels.org/project/llm-interceptor/) for an alternative way.
