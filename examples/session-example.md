# Example session

1. `trouver_service` `{"besoin": "leaking pipe under the sink", "pays": "US", "langue": "en"}` → trade `plombier` with its services.
2. `lister_prestations` `{"metier": "plombier", "pays": "US", "langue": "en"}` → services, timings, consent text.
3. `verifier_lieu` `{"ville_ou_code_postal": "Austin", "pays": "US", "langue": "en"}` → matching towns.
4. Show the consent text to the person and collect name, phone and e-mail **from the person**.
5. `demander_rappel` → the person receives an e-mail and clicks "Confirm my request".

Use your own details when testing: a real e-mail is sent.
