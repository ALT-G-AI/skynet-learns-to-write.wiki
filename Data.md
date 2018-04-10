## Quickstart
To get a numpy sparse array of one-hot encoded words, use ```get_data()``` in ```data_module/get_data.py``` (currently in the ```tom/data``` branch).

## Data in this repository
There are two data sources in this repository. The source of this data is from a [Kaggle Competition](https://www.kaggle.com/c/spooky-author-identification)

Data is stored in the form of a CSV. 

In the training data the data is of the following form:

```
"id","text","author"
"id26305","This process, however, afforded me no means of ascertaining the dimensions of my dungeon; as I might make its circuit, and return to the point whence I set out, without being aware of the fact; so perfectly uniform seemed the wall.","EAP"
"id17569","It never once occurred to me that the fumbling might be a mere mistake.","HPL"
```

The testing data is as follows:
```
"id","text"
"id02310","Still, as I urged our leaving Ireland with such inquietude and impatience, my father thought it best to yield."
"id24541","If a fire wanted fanning, it could readily be fanned with a newspaper, and as the government grew weaker, I have no doubt that leather and iron acquired durability in proportion, for, in a very short time, there was not a pair of bellows in all Rotterdam that ever stood in need of a stitch or required the assistance of a hammer."
```