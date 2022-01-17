# Windows
1. From the project directory in Explorer, open `./proxy/virtudoc-https.pfx`.
2. In the dialog box that appears, select `Current User`
3. Ensure that the path to the PFX file appears, then click next.
4. Leave the password field blank, then click next.
5. Select `Place all certificates in the following store`. Click `Browse` and select `Trusted Root Certificate Authorities`. Click next.
6. Click finish to import the certificate and close the wizard.
7. Launch the Docker Compose stack, including the `proxy` component.
8. Restart your browser and/or your computer.
9. In your browser, go to `https://localhost` and ensure that you do not receive a certificate warning.