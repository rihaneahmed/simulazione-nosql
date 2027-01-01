Risposte di RIHANE
PARTE 1

1:  [{
  $match: {
    tier: "gold"
  }
}]

2: [{
  $match: {
    $and:[
      {age: {$gte: 25}},
      {age: {$lte: 40}},
    ],
    $or:[
      {"address.city": "Milano"},
      {"address.city": "Roma"}
    ]
  }
}]

3: [
  {
    $match:
      /**
       * query: The query in MQL.
       */
      {
        phone: null
      }
  }
]

4:
