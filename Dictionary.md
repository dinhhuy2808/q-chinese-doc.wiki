### delete
 - GET /dictionary/v2/delete/{tab}
 {tab}: tab name
- response: true, false.

### Get word audio stream
 - GET /dictionary/read/{hantu}
- response: stream buffer of audio.

### add word to tab.
 - POST /dictionary/v2/addWordsToUserDictionaryFromDictionary/{tab}/{where}

### get Course Dictionary
 - POST /dictionary/getCourseDic
- body: 
```
{
   "hsk":1,
   "lesson": "1",
   "part":"1"
}
```
- response:
```
[
	{
		"id": 6884,
		"hantu": "ç”Ÿç—…",
		"pinyin": "shÄ“ngbÃ¬ng",
		"nghia1": "sinh bá»‡nh, bá»‹ á»‘m",
		"hsk": 2,
		"lesson": "2",
		"part": "1"
	},
	...
]
```
### translate By Word
 - GET /dictionary/v2/translate/{word}
- response:
```
{
	"id": 9871,
	"hantu": "æ—©",
	"pinyin": "zÇŽo",
	"nghia1": "sá»›m",
	"hanviet": "",
	"hsk": 0,
	"standart": 0,
	"popular": 0
}
```

### getUserTabs
 - POST /dictionary/v2/getUserTabs

- response:
```
{"values":["Từ vựng tiêu chuẩn","Từ vựng thông dụng","test"]}
```

### add To User Dictionary
 - POST /dictionary/v2/addToUserDictionary/{id}/{tab}/{where}
{id}:word id
{tab}:add to target tab
{where}: place of word to add

- response: true, false.

### deleteUserDictionary
 - POST /dictionary/v2/user-dictionary/delete
- body: 
```
{
   "wordIds":"1,2,3,4",
   "tab":"tab name"
}
```
### find Words By KeyWord (Don't use)
 - POST /dictionary/v2/find-words-by-key/{keyWord}

### Get User Dictionary
 - POST /dictionary/v2/getUserDictionary/{tab}

### addWordsToUserDictionary
 - POST /dictionary/v2/addWordsToUserDictionary/{tab}/{where}

### getUserUserDictionaryCreateDate
 - POST /dictionary/v2/getUserUserDictionaryCreateDate/{tab}

### getNonUserDictionary
 - POST /dictionarygetNonUserDictionary/{tab}

### savePracticeWords
 - POST /dictionary/v2/save-practice-words

