.. -*- coding: utf-8 -

Valider un schéma json
====================================================================

Valider schema draft 4
---------------------------------------------------------------------

- installer jayschema : ``npm install -g jayschema``
- ouvrir un fichier schéma json à valider. Par exemple ``monFichierSchema.json``
- éditer le fichier ``SciTE.properties`` (menu --> Options --> Open Local Options File) et ajouter  : ::

    command.go.monFichierSchema.json=jayschema "$(FilePath)"

- revenir au fichier ``monFichierSchema.json`` dans SciTE et F5
