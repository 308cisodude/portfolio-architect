# Upgrade to v1.66.5

Update the DKB Gateway App first and open its Web UI once it has restarted. Start a fresh FinTS refresh. After each approval in the DKB app, click **Check bank approval and continue refresh** in the Gateway. Verify that both FinTS observations show **Available for planning** and that PA recovers after its next poll if all configured sources are fresh.

Update the Portfolio Architect integration and other installed Gateway Apps through the usual update flow to align their versions. If you already installed the v1.66.4 dashboard YAML, you can keep it for this update.
