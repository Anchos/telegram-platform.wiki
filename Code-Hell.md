```python
#!/usr/bin/env python

import urllib.request
import json

def print_bots_field(data, field):
    if field in data:
        if field == 'photo':
            print(data[field].replace("[WIDTH]", "100").replace("[HEIGHT]", "100"))
        else:
            print(field, ' ', data[field])

def get_bots(offset = 0, count = 48):
    contents = urllib.request.urlopen(f"https://storebot.me/api/bots?offset={offset}&count={count}").read()
    data = json.loads(contents)
    for record in data:
        print(" ==--== ")
        for field in ['link', 'name', 'rating', 'published', 'reviews_n', 'comments_n', 'photo', 'status', 'languages', 'localization', 'createdDate', 'updatedDate', 'categoryId', 'desc']:
            print_bots_field(record, field)
        print(record)
    print(len(data))

# get_bots()

def print_stickes_field(data, field):
    if field in data:
        print(field, ' ', data[field])


def get_stickers(page = 1):
    query = urllib.request.Request(f"https://tlgrm.ru/stickers?page={page}&ajax=true")
    # query.add_header('accept-encoding', 'gzip, deflate, br')
    query.add_header('accept','application/json, text/javascript, */*; q=0.01')
    query.add_header('authority','tlgrm.ru')
    query.add_header('x-requested-with','XMLHttpRequest')
    res = urllib.request.urlopen(query).read()
    data = json.loads(res)
    # print(data['data'])
    for record in data['data']:
        print("==--==")
        for field in ['id', 'uuid', 'name', 'name_en', 'link', 'count', 'author', 'compilator', 'installs', 'lang']:
            print_stickes_field(record, field)
        print(record)

get_stickers(1)
```