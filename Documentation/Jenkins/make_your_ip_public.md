```markdown
# Exposing Local Docker Jenkins (`localhost:8080`) for GitHub Webhooks

GitHub rejects `localhost:8080` because GitHub's cloud servers cannot reach a private loopback address (`localhost`) or an internal Docker bridge network (`jenkins-net`) on your local machine.

To fix this without configuring router port forwarding, expose port `8080` through a secure outbound tunnel so GitHub gets a public HTTPS URL that forwards payloads directly to your `jenkins-controller` container.

---

## Option 1: Zero-Install SSH Tunnel via Pinggy (Fastest)

You can run this directly from your Ubuntu WSL2 terminal without downloading any binary or creating an account.

### 1. Start the tunnel in Ubuntu WSL2
```bash
ssh -p 443 -R0:localhost:8080 free.pinggy.io

```

* **Verification:** The terminal displays a public HTTPS URL (e.g., `https://xxxxx.a.free.pinggy.link`). Keep this terminal tab open while testing.

### 2. Configure the GitHub Webhook

1. Open your GitHub repository and go to **Settings > Webhooks > Add webhook**.
2. **Payload URL:** Paste your tunnel URL followed by `/github-webhook/` (the trailing slash is required to avoid a `403 No valid crumb` error):
```text
[https://xxxxx.a.free.pinggy.link/github-webhook/](https://xxxxx.a.free.pinggy.link/github-webhook/)

```


3. **Content type:** Select `application/json`.
4. **Which events would you like to trigger this webhook?:** Select **Just the push event**.
5. Click **Add webhook**.
* **Verification:** Under **Recent Deliveries**, the initial `ping` payload shows a green checkmark with HTTP status `200`.



### 3. Enable the trigger in your Jenkins Pipeline/Job

1. Open your job in Jenkins (`http://localhost:8080`) and click **Configure**.
2. Under **Build Triggers**, check **GitHub hook trigger for GITScm polling** (ensure the **GitHub** plugin is installed under **Manage Jenkins > Plugins**).
3. Click **Save**.
* **Verification:** Push a commit to your GitHub repo; Jenkins automatically queues and runs the build on your connected agent.



---

## Option 2: Run `ngrok` Inside Your `jenkins-net` Docker Network

If you prefer keeping the tunnel inside Docker Desktop on `jenkins-net` (or want a static free domain from ngrok so you don't have to update GitHub every session):

1. Create a free account at [ngrok.com](https://ngrok.com) and copy your **Authtoken** and free **Static Domain**.
2. Launch an `ngrok` container attached to `jenkins-net` pointing at your controller container name (`jenkins-controller:8080`):
```bash
docker run -d --name jenkins-tunnel --network jenkins-net \
  -e NGROK_AUTHTOKEN=<YOUR_AUTHTOKEN> \
  ngrok/ngrok:latest http --url=<YOUR_STATIC_DOMAIN> jenkins-controller:8080

```


* **Verification:** Run `docker logs jenkins-tunnel` and confirm the tunnel session shows `started tunnel` with no authentication errors.


3. Use `https://<YOUR_STATIC_DOMAIN>/github-webhook/` as your GitHub **Payload URL** following Step 2 and Step 3 above.

```

```
