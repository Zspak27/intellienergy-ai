# IntelliEnergy AI — Deployment guide

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

Repository: https://github.com/Zspak27/intellienergy-ai

Demo: https://intellienergy-ai.netlify.app/

1. Clone the repository or download its source. Verify `index.html` is at the publish root.
2. Run `python -m http.server 8000` from that directory and open http://localhost:8000.
3. Upload the folder containing index.html to https://app.netlify.com/drop, or connect the GitHub repository to Netlify with no build command and publish directory `.`.
4. Verify the production URL in a signed-out browser, test the controls and record the deployed commit or file hash.
5. Keep credentials out of Git and browser source. Roll back using a previous verified deploy if needed.

Netlify static hosting does not run a persistent Python or MQTT gateway. For physical mode, host the gateway separately with HTTPS and appropriate CORS; an HTTPS page may block an insecure gateway.

Deployment links are supplied project records, not evidence of commercial usage.
