The website uses Jekyll's [data files support](https://jekyllrb.com/docs/datafiles/) to store and generate information about the Company's positions vacant.

The file at `website/_data/positions-vacant.yml` contains the information necessary to produce the list of positions vacant at [rzzt.io/positions-vacant/](https://rzzt.io/positions-vacant). Each position has an entry like this:

```
- advertised: YYYY-MM-DD
  position: "Position Title"
  salary: "Salary Details"
  description: "Donec ullamcorper nulla non metus auctor fringilla."
  contact: "risus@rzzt.io"
```

Usually the Company Secretary (secretary@rzzt.io) will be the contact point, but any appropriate email address can be used to receive enquiries and applications.

Positions can be added, removed or updated by editing the file at `website/_data/positions-vacant.yml`.