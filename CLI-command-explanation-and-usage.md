# add 

The command add helps to add the directory in configuration file so that crawler will crawl it.

# list 

This command list directories which is mentioned or previously added with add command. Achoz will make searchable those only which is mentioned in configutration file. You can view all directory with this command eg: achoz list 
```
$ achoz list
0 '~/project/achoz/crawler/sample'
1 '/home/kcubeterm/project/achoz'
2 '/home/kcubeterm/project/achoz/lol'
3 '/home/kcubeterm'

```

the index will help in removing directory from list. 
# remove 

This is opposite of add command. use it to remove directory from list. Get directory id from list command. see above. 
eg: achoz remove 1 

# crawl 

Command crawl help us to crawl all files, documents etc. The crawler is able to crawl pdf, word, excel, powerpoint files etc. 

# index 
It use to feed all crawled info into achoz engine. Before execute this command, ensure achoz engine is running otherwise it will be failed. 

# engine 
The heart of achoz. it staets web interface and typesense server. 