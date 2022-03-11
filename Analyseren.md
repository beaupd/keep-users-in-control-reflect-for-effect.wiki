## Database & api:
Voor de database hebben we een structuur bedacht.
```javascript
GEBRUIKER {
email: string,
vragenlijsten: [
  {
    vragenlijst: foreign key(vragenlijst id),
    metingen: [
      {
        meting: string,
        status: string,
        antwoorden: [
          {
            competentie: naam,
            vragen: [
              {
                vraag: string,
                subvraag: number
              }
            ]
          }
        ]
      }
    ]
  }
]

}
```