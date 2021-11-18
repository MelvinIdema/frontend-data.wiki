![](https://github.com/MelvinIdema/functional-programming/raw/main/logbook/punkapilogo.png)

This project uses data from [Punkapi](https://punkapi.com/). An enormous specialty beer catalogue. For all possible ways to communicate with PunkAPI I refer to their [own documentation](https://punkapi.com/documentation/v2).

To make it as painless as possible to swap APIs I tried to build a layer between PunkAPI and the application. In contrast to the Functional Programming project this time I used the D3 .json method and put the raw data through the transformBeer function. Found in the `js/helpers/transformBeer.js` JavaScript file.