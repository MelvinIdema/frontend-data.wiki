On the basis of the D3 JavaScript library I tried to not only visualize the data. But also to transform the data by using the D3 transform methods. However, my dataset wasn't extensive enough to really make use of all the great functionalities of D3.

# What is D3 actually?

[D3 is not a data visualization library](https://medium.com/@Elijah_Meeks/d3-is-not-a-data-visualization-library-67ba549e8520). I would like to put extra emphasis on that. It has such an extensive amount of methods that can help you with your data. A jQuery like part, an animation part, an analysis part, an animation part and of course a dataviz part. 

## The jQuery like part
With the jQuery like part I mean the part of D3 that helps you with your DOM manipulation and it's in the core of this project. By using the `.join()` method you connect your data - usually in an array - with elements in your DOM. Now, whenever your data is added, updated or removed it'll reflect this in the DOM. But not automatically; you have to actually run the D3 chain again in order to see the changes. However, by using a key function you can keep the connection between certain data and the DOM. Like this:

```js
.data(data, function(d) {
            return d;
        })
```
Now D3 will recognize the DOM elements by their unique ID. Just like React can! But the obvious main methods are select, selectAll, text, attr, style etc.. Everything DOM manipulation really.

## The Data Utilities part (LoDash)
A great data utility feature I've used in this project is the `d3.extent()` method. Which gives you back an array with the lowest and highest value in an array. But the great thing about this is, is that you can give it a function to map. So that you can grab the lowest and highest value of an object. As follows:

```js
d3.extent(data, d => d.amount)
```


## The analysis part
D3 makes it super easy to parse JSON or CSV files with its data analysis methods. I've used this in this project like follows:
```js
d3.json('https://api.punkapi.com/v2/beers/random')
    .then(rawData => /* etc.. */)
```

## The animation part
I haven't found the time to actually implement this. But by using the `.transition()` method on a selection and then the `.duration()`, `.ease()` and `.delay()` methods you can easily create slick animations with D3! More on this is found here: https://www.d3indepth.com/transitions/

## The dataviz part
This is the real meat of D3 and the really interesting ones as well. This is everything that can decorate or draw your data. In this project I make use of the arcGenerator to create a really cool looking pie chart. By combining the arcGenerator with the `pie()` data transformation method I created nice looking pie charts of different ingredients in the beers:

![](https://github.com/MelvinIdema/frontend-data/blob/development/assets/charts.png)