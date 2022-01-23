1- Create a directory in which you want to put your library:
```
mkdir mypythonlibrary
```

2- install dependencies:
```
pip3 install wheel setuptools twine
```

3- open "mypythonlibrary" directory in vscode and
```
Create an empty file called setup.py
Create an empty file called README.md. This is the place where you can write markdown to describe the contents of your library for others.
Create a folder called mypythonlib, or whatever you want your Python library to be called when you pip install it.
Create an empty file inside mypythonlib that is called __init__.py
Alsoin the same folder, create a file called myfunctions.py
Finally, create a folder tests in your root folder. Inside, create an empty __init__.py file and an empty test_myfunctions.py.
```

4- Create content for your library:
```
To put functions inside your library, you can place them in the myfunctions.py file
```
```
from math import radians, cos, sin, asin, sqrt
def haversine(lon1: float, lat1: float, lon2: float, lat2: float) -> float:
    """
    Calculate the great circle distance between two points on the 
    earth (specified in decimal degrees), returns the distance in
    meters.
    All arguments must be of equal length.
    :param lon1: longitude of first place
    :param lat1: latitude of first place
    :param lon2: longitude of second place
    :param lat2: latitude of second place
    :return: distance in meters between the two sets of coordinates
    """
    # Convert decimal degrees to radians
    lon1, lat1, lon2, lat2 = map(radians, [lon1, lat1, lon2, lat2])

    # Haversine formula
    dlon = lon2 - lon1
    dlat = lat2 - lat1
    a = sin(dlat/2)**2 + cos(lat1) * cos(lat2) * sin(dlon/2)**2
    c = 2 * asin(sqrt(a))
    r = 6371 # Radius of earth in kilometers
    return c * r
```
