# gd.py
### Introduction
gd.py is a Geometry Dash API Wrapper, which is written in Python. This is the first ever documentation about this library, but the second one will for sure be done on [readthedocs.io](https://readthedocs.io/), where [I](https://github.com/NeKitDSS/) plan to make the entire documentation when gd.py gets into stable release.
## Short example
Here is little example of usage of this library:
```python
import gd #importing gd module
client = gd.client() #most of the functions are based on 'gd.client()'
song = client.get_song(633206) #searches gd servers for song by this id, 
#returns 'gd.Song()' object if succeeded, raises error otherwise
print(song)
```
output:
```
[gd.Song]
[ID][633206]
[Name][Random Song 01]
[Author][RobTop]
[Links]
[Basic][https://www.newgrounds.com/audio/listen/633206]
[Download][http://audio.ngfiles.com/633000/633206_Random-Song-01.mp3]
```
That was a basic example. Next page is all about functions and structure and etc.