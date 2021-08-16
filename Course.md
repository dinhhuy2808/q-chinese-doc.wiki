
### Get All Courses
 - POST /course/getAllCourses
- response:
```
[
	{
		"hsk": 1,
		"lesson": "15"
	},
	{
		"hsk": 2,
		"lesson": "15"
	},
	{
		"hsk": 3,
		"lesson": "20"
	},
	{
		"hsk": 4,
		"lesson": "21"
	},
	{
		"hsk": 5,
		"lesson": "36"
	},
	{
		"hsk": 6,
		"lesson": "40"
	}
]
```
### get Quiz By HSK and Lesson No
 - POST /course/v2/getQuiz/{hsk}/{lesson}
- response:

```
[
	{
		"type": "1",
		"number": "1",
		"header": "<div class=\"field-image\"> \n <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-1.jpg\" alt=\"\"> \n</div> \n<div class=\"field-audio\"> \n <audio controls controlslist=\"nodownload\"> \n  <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19626.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n </audio>\n <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n </div>  \n <br> \n</div> \n<div class=\"text-center field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>å¥¹</span><rt class=\"d-none\">TÄ�</rt><span>ä¹°äº†</span><rt class=\"d-none\">mÇŽile</rt><span>äº”</span><rt class=\"d-none\">wÇ”</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>é¸¡è›‹ã€‚</span><rt class=\"d-none\">jÄ«dÃ n.</rt></ruby></p> \n</div>",
		"body": [
			{
				"number": "1",
				"value": {
					"A": "<i class=\"fa fa-check\"></i>",
					"B": "<i class=\"fa fa-times\"></i>"
				}
			}
		],
		"category": "NGHE"
	},
        {
		"type": "2",
		"number": "11-15",
		"header": "<div class=\"field-items\"> \n <div class=\"field-option-wrap field-image\" data-no=\"0\"> \n  <div class=\"field-option\"> <span class=\"field-no\">A</span> \n   <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-11-1.jpg\" alt=\"\"> \n  </div> \n </div> \n <div class=\"field-option-wrap field-image\" data-no=\"1\"> \n  <div class=\"field-option\"> <span class=\"field-no\">B</span> \n   <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-11-2.jpg\" alt=\"\"> \n  </div> \n </div> \n <div class=\"field-option-wrap field-image\" data-no=\"2\"> \n  <div class=\"field-option\"> <span class=\"field-no\">C</span> \n   <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-11-3.jpg\" alt=\"\"> \n  </div> \n </div> \n <div class=\"field-option-wrap field-image\" data-no=\"3\"> \n  <div class=\"field-option\"> <span class=\"field-no\">D</span> \n   <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-11-4.jpg\" alt=\"\"> \n  </div> \n </div> \n <div class=\"field-option-wrap field-image\" data-no=\"4\"> \n  <div class=\"field-option\"> <span class=\"field-no\">E</span> \n   <img src=\"http://f.hskcdn.com/cms/res/180123/2-6-11-5.jpg\" alt=\"\"> \n  </div> \n </div> \n</div>",
		"body": [
			{
				"number": "11",
				"header": "<div class=\"field-inline-group\"> \n <div class=\"field-audio\"> \n  <audio controls controlslist=\"nodownload\"> \n   <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19637.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n  </audio> \n  <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n  </div> \n  <br> \n </div>  \n</div> \n<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>å¸®</span><rt class=\"d-none\">BÄ�ng</rt><span>æˆ‘</span><rt class=\"d-none\">wÇ’</rt><span>çœ‹</span><rt class=\"d-none\">kÃ n</rt><span>ä¸€ä¸‹ï¼ŒçŽ°åœ¨</span><rt class=\"d-none\">yÃ­xiÃ ï¼ŒxiÃ nzÃ i</rt><span>å‡ </span><rt class=\"d-none\">jÇ�</rt><span>ç‚¹</span><rt class=\"d-none\">diÇŽn</rt><span>äº†ï¼Ÿ</span><rt class=\"d-none\">le?</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>çŽ°åœ¨</span><rt class=\"d-none\">XiÃ nzÃ i</rt><span>å¿«</span><rt class=\"d-none\">kuÃ i</rt><span>ä¸ƒ</span><rt class=\"d-none\">qÄ«</rt><span>ç‚¹</span><rt class=\"d-none\">diÇŽn</rt><span>å��</span><rt class=\"d-none\">shÃ­</rt><span>åˆ†</span><rt class=\"d-none\">fÄ“n</rt><span>äº†ã€‚</span><rt class=\"d-none\">le.</rt></ruby></p> \n</div>",
				"value": {
					"A": "",
					"B": "",
					"C": "",
					"D": "",
					"E": ""
				}
			},
			{
				"number": "12",
				"header": "<div class=\"field-inline-group\"> \n <div class=\"field-audio\"> \n  <audio controls controlslist=\"nodownload\"> \n   <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19638.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n  </audio> \n  <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n  </div> \n  <br> \n </div>  \n</div> \n<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>è¿™ä¸ª</span><rt class=\"d-none\">ZhÃ¨ge</rt><span>é¢˜</span><rt class=\"d-none\">tÃ­</rt><span>ä½ </span><rt class=\"d-none\">nÇ�</rt><span>ä¼š</span><rt class=\"d-none\">huÃ¬</rt><span>å�š</span><rt class=\"d-none\">zuÃ²</rt><span>å�—ï¼Ÿ</span><rt class=\"d-none\">ma?</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>å¯¹ä¸�èµ·ï¼Œæˆ‘</span><rt class=\"d-none\">DuÃ¬buqÇ�ï¼ŒwÇ’</rt><span>ä¸�</span><rt class=\"d-none\">bÃº</rt><span>ä¼šã€‚</span><rt class=\"d-none\">huÃ¬.</rt></ruby></p> \n</div>",
				"value": {
					"A": "",
					"B": "",
					"C": "",
					"D": "",
					"E": ""
				}
			},
			{
				"number": "13",
				"header": "<div class=\"field-inline-group\"> \n <div class=\"field-audio\"> \n  <audio controls controlslist=\"nodownload\"> \n   <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19639.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n  </audio> \n  <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n  </div> \n  <br> \n </div>  \n</div> \n<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>æˆ‘ä»¬</span><rt class=\"d-none\">WÇ’men</rt><span>åŽ»</span><rt class=\"d-none\">qÃ¹</rt><span>æ—�è¾¹</span><rt class=\"d-none\">pÃ¡ngbiÄ�n</rt><span>é‚£ä¸ª</span><rt class=\"d-none\">nÃ ge</rt><span>å•†åº—</span><rt class=\"d-none\">shÄ�ngdiÃ n</rt><span>çœ‹çœ‹ã€‚</span><rt class=\"d-none\">kÃ nkan.</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>ä»€ä¹ˆï¼Ÿä½ </span><rt class=\"d-none\">ShÃ©nmeï¼ŸNÇ�</rt><span>è¿˜</span><rt class=\"d-none\">hÃ¡i</rt><span>è¦�</span><rt class=\"d-none\">yÃ o</rt><span>ä¹°</span><rt class=\"d-none\">mÇŽi</rt><span>ä»€ä¹ˆï¼Ÿ</span><rt class=\"d-none\">shÃ©nme?</rt></ruby></p> \n</div>",
				"value": {
					"A": "",
					"B": "",
					"C": "",
					"D": "",
					"E": ""
				}
			},
			{
				"number": "14",
				"header": "<div class=\"field-inline-group\"> \n <div class=\"field-audio\"> \n  <audio controls controlslist=\"nodownload\"> \n   <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19640.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n  </audio> \n  <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n  </div> \n  <br> \n </div>  \n</div> \n<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>è°¢è°¢</span><rt class=\"d-none\">XiÃ¨xie</rt><span>ä½ </span><rt class=\"d-none\">nÇ�</rt><span>é€�</span><rt class=\"d-none\">sÃ²ng</rt><span>æˆ‘</span><rt class=\"d-none\">wÇ’</rt><span>å›žæ�¥ã€‚</span><rt class=\"d-none\">huÃ­lai.</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>ä¸�</span><rt class=\"d-none\">BÃº</rt><span>å®¢æ°”ï¼Œå†�è§�ï¼Œæ˜Žå¤©</span><rt class=\"d-none\">kÃ¨qiï¼ŒzÃ ijiÃ nï¼ŒmÃ­ngtiÄ�n</rt><span>è§�ã€‚</span><rt class=\"d-none\">jiÃ n.</rt></ruby></p> \n</div>",
				"value": {
					"A": "",
					"B": "",
					"C": "",
					"D": "",
					"E": ""
				}
			},
			{
				"number": "15",
				"header": "<div class=\"field-inline-group\"> \n <div class=\"field-audio\"> \n  <audio controls controlslist=\"nodownload\"> \n   <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19641.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n  </audio> \n  <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n  </div> \n  <br> \n </div>  \n</div> \n<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>å–‚ï¼Œæ˜ŸæœŸ</span><rt class=\"d-none\">WÃ©iï¼ŒxÄ«ngqÄ«</rt><span>å…­</span><rt class=\"d-none\">liÃ¹</rt><span>æ€Žä¹ˆæ ·ï¼Ÿ</span><rt class=\"d-none\">zÄ›nmeyÃ ng?</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>ä¸�</span><rt class=\"d-none\">BÃ¹</rt><span>å¥½ï¼Œä¸ºä»€ä¹ˆ</span><rt class=\"d-none\">hÇŽoï¼ŒwÃ¨ishÃ©nme</rt><span>ä¸�</span><rt class=\"d-none\">bÃ¹</rt><span>æ˜ŸæœŸ</span><rt class=\"d-none\">xÄ«ngqÄ«</rt><span>æ—¥</span><rt class=\"d-none\">rÃ¬</rt><span>å‘¢ï¼Ÿ</span><rt class=\"d-none\">ne?</rt></ruby></p> \n</div>",
				"value": {
					"A": "",
					"B": "",
					"C": "",
					"D": "",
					"E": ""
				}
			}
		],
		"category": "NGHE"
	},
        {
		"type": "3",
		"number": "21",
		"header": "<div class=\"field-subject ans-hide\"> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>ä½ </span><rt class=\"d-none\">NÇ�</rt><span>æœ‰</span><rt class=\"d-none\">yÇ’u</rt><span>å‡ </span><rt class=\"d-none\">jÇ�</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>å­©å­�ï¼Ÿ</span><rt class=\"d-none\">hÃ¡iziï¼Ÿ</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>æˆ‘</span><rt class=\"d-none\">WÇ’</rt><span>æœ‰</span><rt class=\"d-none\">yÇ’u</rt><span>ä¸¤</span><rt class=\"d-none\">liÇŽng</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>å„¿å­�ï¼Œä¸€</span><rt class=\"d-none\">Ã©rziï¼ŒyÃ­</rt><span>ä¸ª</span><rt class=\"d-none\">gÃ¨</rt><span>ä¸ƒ</span><rt class=\"d-none\">qÄ«</rt><span>å²�ï¼Œä¸€</span><rt class=\"d-none\">suÃ¬ï¼ŒyÃ­</rt><span>ä¸ª</span><rt class=\"d-none\">gÃ¨</rt><span>ä¹�</span><rt class=\"d-none\">jiÇ”</rt><span>å²�ã€‚</span><rt class=\"d-none\">suÃ¬.</rt></ruby></p> \n</div> \n<div class=\"field-question ans-hide\"> \n <p class=\"pinyin\"><ruby><span>ç”·çš„</span><rt class=\"d-none\">NÃ¡nde</rt><span>æœ‰</span><rt class=\"d-none\">yÇ’u</rt><span>å‡ </span><rt class=\"d-none\">jÇ�</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>å­©å­�ï¼Ÿ</span><rt class=\"d-none\">hÃ¡izi?</rt></ruby></p> \n</div> \n<div class=\"field-audio\"> \n <audio controls controlslist=\"nodownload\"> \n  <source src=\"http://f.hskcdn.com/old/web/34/67/414/audio/topic/19648.mp3\" type=\"audio/mpeg\"> Your browser does not support the audio element. \n </audio>\n <div> <button class=\"btn\"><img src=\"assets/images/numbers/undo.svg\" onclick=\"previous(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> <button class=\"btn mr-4\"><img src=\"assets/images/numbers/redo.svg\" onclick=\"next(this)\" alt=\"\" width=\"30px\" height=\"30px\"></button> \n </div>  \n <br> \n</div>",
		"body": [
			{
				"number": "21",
				"value": {
					"A": "<p class=\"pinyin\"><ruby><span>ä¸€</span><rt class=\"d-none\">yÃ­</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt></ruby></p>",
					"B": "<p class=\"pinyin\"><ruby><span>ä¸¤</span><rt class=\"d-none\">liÇŽng</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt></ruby></p>",
					"C": "<p class=\"pinyin\"><ruby><span>ä¸‰</span><rt class=\"d-none\">sÄ�n</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt></ruby></p>"
				}
			}
		],
		"category": "NGHE"
	},
        {
		"type": "4",
		"number": "56",
		"header": "",
		"body": [
			{
				"number": "56",
				"value": {
					"A": "è‡³å°‘æˆ‘ä»¬åŠªåŠ›è¿‡",
					"B": "å�³ä½¿å¤±è´¥äº†ä¹Ÿæ²¡å…³ç³»",
					"C": "æœºä¼šæ�¥äº†ï¼Œå°±è¯¥ä¸»åŠ¨åŽ»è¯•ä¸€è¯•"
				}
			}
		],
		"category": "DOC_HIEU"
	},
        {
		"type": "5",
		"number": "41-45",
		"header": "<div class=\"field-option\"> <span class=\"field-no\">A</span> \n <p class=\"pinyin\"><ruby><span>æ‰‹è¡¨</span><rt class=\"d-none\">shÇ’ubiÇŽo</rt></ruby></p> \n</div> \n<div class=\"field-option\"> <span class=\"field-no\">B</span> \n <p class=\"pinyin\"><ruby><span>æ‰¾</span><rt class=\"d-none\">zhÇŽo</rt></ruby></p> \n</div> \n<div class=\"field-option\"> <span class=\"field-no\">C</span> \n <p class=\"pinyin\"><ruby><span>æ…¢</span><rt class=\"d-none\">mÃ n</rt></ruby></p> \n</div> \n<div class=\"field-option\"> <span class=\"field-no\">D</span> \n <p class=\"pinyin\"><ruby><span>æ´—æ´—</span><rt class=\"d-none\">xÇ�xi</rt></ruby></p> \n</div> \n<div class=\"field-option\"> <span class=\"field-no\">E</span> \n <p class=\"pinyin\"><ruby><span>ç”Ÿæ—¥</span><rt class=\"d-none\">shÄ“ngrÃ¬</rt></ruby></p> \n</div>",
		"headingOptions": {
			"A": "<ruby><span>æ‰‹è¡¨</span><rt class=\"d-none\">shÇ’ubiÇŽo</rt></ruby>",
			"B": "<ruby><span>æ‰¾</span><rt class=\"d-none\">zhÇŽo</rt></ruby>",
			"C": "<ruby><span>æ…¢</span><rt class=\"d-none\">mÃ n</rt></ruby>",
			"D": "<ruby><span>æ´—æ´—</span><rt class=\"d-none\">xÇ�xi</rt></ruby>",
			"E": "<ruby><span>ç”Ÿæ—¥</span><rt class=\"d-none\">shÄ“ngrÃ¬</rt></ruby>"
		},
		"body": [
			{
				"number": "41",
				"header": "<div class=\"field-subject\"> \n <p class=\"pinyin\"><ruby><span>è¿™</span><rt class=\"d-none\">ZhÃ¨</rt><span>å�—å„¿</span><rt class=\"d-none\">kuÃ ir</rt><span>()</span><rt class=\"d-none\">()</rt><span>æ˜¯</span><rt class=\"d-none\">shÃ¬</rt><span>ä»–</span><rt class=\"d-none\">tÄ�</rt><span>å¦»å­�</span><rt class=\"d-none\">qÄ«zi</rt><span>çš„</span><rt class=\"d-none\">de</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n</div> \n<div class=\"field-select\"></div>",
				"value": {}
			},
			{
				"number": "42",
				"header": "<div class=\"field-subject\"> \n <p class=\"pinyin\"><ruby><span>ç­‰</span><rt class=\"d-none\">DÄ›ng</rt><span>ä¸€ä¸‹</span><rt class=\"d-none\">yÃ­xiÃ </rt><span>ï¼Œ</span><rt class=\"d-none\">ï¼Œ</rt><span>è‹¹æžœ</span><rt class=\"d-none\">pÃ­ngguÇ’</rt><span>()</span><rt class=\"d-none\">()</rt><span>å†�</span><rt class=\"d-none\">zÃ i</rt><span>å�ƒ</span><rt class=\"d-none\">chÄ«</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n</div> \n<div class=\"field-select\"></div>",
				"value": {}
			},
			{
				"number": "43",
				"header": "<div class=\"field-subject\"> \n <p class=\"pinyin\"><ruby><span>æ¬¢è¿Ž</span><rt class=\"d-none\">HuÄ�nyÃ­ng</rt><span>ä¸‹</span><rt class=\"d-none\">xiÃ </rt><span>æ¬¡</span><rt class=\"d-none\">cÃ¬</rt><span>å†�</span><rt class=\"d-none\">zÃ i</rt><span>æ�¥</span><rt class=\"d-none\">lÃ¡i</rt><span>ï¼Œ</span><rt class=\"d-none\">ï¼Œ</rt><span>æ‚¨</span><rt class=\"d-none\">nÃ­n</rt><span>()</span><rt class=\"d-none\">()</rt><span>èµ°</span><rt class=\"d-none\">zÇ’u</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n</div> \n<div class=\"field-select\"></div>",
				"value": {}
			},
			{
				"number": "44",
				"header": "<div class=\"field-subject\"> \n <p class=\"pinyin\"><ruby><span>ä»Šå¤©</span><rt class=\"d-none\">JÄ«ntiÄ�n</rt><span>æ˜¯</span><rt class=\"d-none\">shÃ¬</rt><span>26</span><rt class=\"d-none\">26</rt><span>å�·</span><rt class=\"d-none\">hÃ o</rt><span>ï¼Œ</span><rt class=\"d-none\">ï¼Œ</rt><span>ç¦»</span><rt class=\"d-none\">lÃ­</rt><span>æˆ‘</span><rt class=\"d-none\">wÇ’</rt><span>çš„</span><rt class=\"d-none\">de</rt><span>()</span><rt class=\"d-none\">()</rt><span>è¿˜</span><rt class=\"d-none\">hÃ¡i</rt><span>æœ‰</span><rt class=\"d-none\">yÇ’u</rt><span>ä¸€</span><rt class=\"d-none\">yÃ­</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>å¤š</span><rt class=\"d-none\">duÅ�</rt><span>æ˜ŸæœŸ</span><rt class=\"d-none\">xÄ«ngqÄ«</rt><span>å‘¢</span><rt class=\"d-none\">ne</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n</div> \n<div class=\"field-select\"></div>",
				"value": {}
			},
			{
				"number": "45",
				"header": "<div class=\"field-subject\"> \n <p class=\"pinyin\"><ruby><span>å¥³</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>çœ‹è§�</span><rt class=\"d-none\">KÃ njiÃ n</rt><span>é«˜</span><rt class=\"d-none\">GÄ�o</rt><span>è€�å¸ˆ</span><rt class=\"d-none\">lÇŽoshÄ«</rt><span>äº†</span><rt class=\"d-none\">le</rt><span>å�—</span><rt class=\"d-none\">ma</rt><span>ï¼Ÿ</span><rt class=\"d-none\">ï¼Ÿ</rt><span>å¤–é�¢</span><rt class=\"d-none\">WÃ imiÃ n</rt><span>æœ‰</span><rt class=\"d-none\">yÇ’u</rt><span>ä¸ª</span><rt class=\"d-none\">ge</rt><span>å­¦ç”Ÿ</span><rt class=\"d-none\">xuÃ©shÄ“ng</rt><span>()</span><rt class=\"d-none\">()</rt><span>ä»–</span><rt class=\"d-none\">tÄ�</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n <p class=\"pinyin\"><ruby><span>ç”·</span><rt class=\"d-none\">&nbsp;</rt><span>:</span><rt class=\"d-none\">&nbsp;</rt><span>ä»–</span><rt class=\"d-none\">TÄ�</rt><span>åœ¨</span><rt class=\"d-none\">zÃ i</rt><span>408</span><rt class=\"d-none\">408</rt><span>æ•™å®¤</span><rt class=\"d-none\">jiÃ oshÃ¬</rt><span>ã€‚</span><rt class=\"d-none\">.</rt></ruby></p> \n</div> \n<div class=\"field-select\"></div>",
				"value": {}
			}
		],
		"category": "DOC_HIEU"
	},
        {
		"type": "6",
		"number": "71-75",
		"header": "<div class=\"field-image\"> \n <img src=\"http://f.hskcdn.com/res/exr/6/z/images/14/71-75.jpg\" alt=\"\"> \n</div> \n<div class=\"field-subject\"> \n <p><span class=\"label-words\" data-wid=\"3864\">å�‡è®¾</span>,ä¸¤å��çŠ¯ç½ª<span class=\"label-words\" data-wid=\"4983\">å«Œç–‘</span>äººå› æ¶‰å«Œå…±å�Œ<span class=\"label-words\" data-wid=\"3321\">ç›—çªƒ</span>è€Œè¢«<span class=\"label-words\" data-wid=\"3999\">æ‹˜ç•™</span>,è­¦æ–¹å°†ä¸¤äººåˆ†å¼€å…³æŠ¼,å¹¶å¯¹ä»–ä»¬åˆ†åˆ«è¿›è¡Œè®¯é—®ã€‚è­¦æ–¹å�‘ä»–ä»¬æ��ä¾›ä»¥ä¸‹ç›¸å�Œçš„é€‰æ‹©:è‹¥ä¸€äººè®¤ç½ªå¹¶ä½œè¯�æŒ‡æŽ§å¯¹æ–¹,è€Œå¯¹æ–¹ä¿�æŒ�<span class=\"label-words\" data-wid=\"1537\">æ²‰é»˜</span>,<span class=\"child-number\" data-child=\"31603\" id=\"71\" onclick=\"chooseQuestion(71)\" style=\"cursor: pointer;border-bottom: 1px solid #39a0ff;color:red\" selected=\"false\">71<span class=\"child-select rev-hide\"></span></span>ï¼Œ<span class=\"label-words\" data-wid=\"1537\">æ²‰é»˜</span>è€…å°†è¢«åˆ¤åˆ‘10å¹´;è‹¥äºŒäººéƒ½ä¿�æŒ�<span class=\"label-words\" data-wid=\"1537\">æ²‰é»˜</span>,åˆ™äºŒäººå°†éƒ½è¢«åˆ¤åˆ‘ä¸€å¹´;è‹¥äºŒäººäº’ç›¸æ£€ä¸¾ï¼Œåˆ™äºŒäººéƒ½å°†è¢«åˆ¤åˆ‘5å¹´ã€‚</p> \n <p>é‚£ä¹ˆ,è¿™ä¸¤å��çŠ¯ç½ª<span class=\"label-words\" data-wid=\"4983\">å«Œç–‘</span>äººä¼šæ€Žä¹ˆé€‰æ‹©å‘¢?æˆ‘ä»¬å�¯ä»¥çœ‹åˆ°,<span class=\"child-number\" data-child=\"31604\" id=\"72\" onclick=\"chooseQuestion(72)\" style=\"cursor: pointer;border-bottom: 1px solid #39a0ff;color:red\" selected=\"false\">72<span class=\"child-select rev-hide\"></span></span>ï¼Œæ— ç–‘æ˜¯éƒ½ä¿�æŒ�<span class=\"label-words\" data-wid=\"1537\">æ²‰é»˜</span>,è¿™æ ·åŽŸæœ¬é¡»æœ�åˆ‘5åˆ°10å¹´,çŽ°åœ¨å�ªéœ€è¦�åœ¨<span class=\"label-words\" data-wid=\"3882\">ç›‘ç‹±</span>å¾…ä¸€å¹´å�³å�¯ã€‚å�¯æ˜¯æœ‰ä¸€ä¸ªé—®é¢˜,<span class=\"child-number\" data-child=\"31605\" id=\"73\" onclick=\"chooseQuestion(73)\" style=\"cursor: pointer;border-bottom: 1px solid #39a0ff;color:red\" selected=\"false\">73<span class=\"child-select rev-hide\"></span></span>ï¼Œé‚£ä¹ˆè‡ªå·±çš„<span class=\"label-words\" data-wid=\"1537\">æ²‰é»˜</span>ä¸�ä»…æ²¡æœ‰æ�¢æ�¥æ›´è½»çš„å¤„ç½š,å��è€Œä¼šç»™è‡ªå·±æ‹›è‡´10å¹´çš„ç‰¢ç‹±ä¹‹ç�¾ã€‚è€Œå¦‚æžœé€‰æ‹©å°†å¯¹æ–¹ä¾›å‡º,è‡ªå·±å°±å�¯ä»¥æ— ç½ª<span class=\"label-words\" data-wid=\"4684\">é‡Šæ”¾</span>,å¯¹äºŽä¸ªäººæ�¥è¯´,è¿™æ— ç–‘æ˜¯æœ€ä½³çš„é€‰æ‹©ã€‚</p> \n <p>è¿™æ˜¯èµ¤è£¸è£¸çš„äº‹å…³åˆ‡èº«åˆ©ç›Šçš„é—®é¢˜,ä¸¤ä¸ªå�„å¤„ä¸€å®¤çš„å›šçŠ¯,å¾ˆå¿«å°±ä¼šæ€€ç–‘å¯¹æ–¹ã€‚<span class=\"child-number\" data-child=\"31606\" id=\"74\" onclick=\"chooseQuestion(74)\" style=\"cursor: pointer;border-bottom: 1px solid #39a0ff;color:red\" selected=\"false\">74<span class=\"child-select rev-hide\"></span></span>ï¼ŒçŒœå¿Œå¯¹æ–¹æ˜¯å¿…ç„¶çš„å¿ƒç�†æ´»åŠ¨ã€‚é‚£ä¹ˆ,æœ€ç¨³å¦¥çš„åŠžæ³•å°±æ˜¯åœ¨å¯¹æ–¹ä¸‹æ‰‹ä¹‹å‰�ä¾›å‡ºå¯¹æ–¹ã€‚äºŽæ˜¯,<span class=\"child-number\" data-child=\"31607\" id=\"75\" onclick=\"chooseQuestion(75)\" style=\"cursor: pointer;border-bottom: 1px solid #39a0ff;color:red\" selected=\"false\">75<span class=\"child-select rev-hide\"></span></span>ã€‚</p> \n</div>",
		"body": [
			{
				"number": "71-75",
				"value": {
					"A": "å�‡å¦‚å¯¹æ–¹ä¾›å‡ºè‡ªå·±",
					"B": "é‚£ä¹ˆè¿™ä¸ªäººå°†é©¬ä¸ŠèŽ·é‡Š",
					"C": "æœ€ç¬¦å�ˆå�Œæ–¹å…±å�Œåˆ©ç›Šçš„é€‰æ‹©",
					"D": "ä»–ä»¬æ— æ³•äº¤æµ�å¹¶ä¸”è¾¾æˆ�ä¸€è‡´",
					"E": "æœ€å�¯èƒ½çš„ç»“æžœå°±æ˜¯ä¸¤ä¸ªäººéƒ½å°†è¢«åˆ¤åˆ‘5å¹´"
				}
			}
		],
		"category": "DOC_HIEU"
	}

]
```

### get Raw Quiz By HSK and Lesson No
 - GET /course/v2/get-raw-quiz/{hsk}/{lesson}
- response:
```
[
{
        "type": "5",
        "number": "1-5",
        "header": {
            "description": "A 11.1a B 11.1b C 11.1c D 11.1d E 11.1e"
        },
        "headingOptions": {
            "A": {
                "image": "https://resource.qchinese.net/images/Test/3/11.1a.png",
                "description": ""
            },
            "B": {
                "image": "https://resource.qchinese.net/images/Test/3/11.1b.png",
                "description": ""
            },
            "C": {
                "image": "https://resource.qchinese.net/images/Test/3/11.1c.png",
                "description": ""
            },
            "D": {
                "image": "https://resource.qchinese.net/images/Test/3/11.1d.png",
                "description": ""
            },
            "E": {
                "image": "https://resource.qchinese.net/images/Test/3/11.1e.png",
                "description": ""
            }
        },
        "body": [
            {
                "number": "1",
                "header": {
                    "audio": "https://resource.qchinese.net/audios/Test/3/HSK3-11 - question 3.mp3"
                },
                "listenContent": "女：你一直看手表，有什么着急的事情吗？\n男：我九点前必须回到办公室，经理有事情找我，再见。"
            },
            {
                "number": "2",
                "header": {
                    "audio": "https://resource.qchinese.net/audios/Test/3/HSK3-11 - question 4.mp3"
                },
                "listenContent": "男：你想什么呢？要出去吗？\n女：明天同学结婚，我在想穿哪双鞋好呢。"
            },
            {
                "number": "3",
                "header": {
                    "audio": "https://resource.qchinese.net/audios/Test/3/HSK3-11 - question 5.mp3"
                },
                "listenContent": "女：你每天都骑自行车上下班？\n男：是，我骑了四个月了，一共瘦了六斤。"
            },
            {
                "number": "4",
                "header": {
                    "audio": "https://resource.qchinese.net/audios/Test/3/HSK3-11 - question 6.mp3"
                },
                "listenContent": "男：真的不需要吃药吗？\n女：不需要，回去多喝水，休息两天就好了。"
            },
            {
                "number": "5",
                "header": {
                    "audio": "https://resource.qchinese.net/audios/Test/3/HSK3-11 - question 7.mp3"
                },
                "listenContent": "女：你看，上次出现的问题，我已经解决了。\n男：好极了！只是你要注意身体，我记得你有一个多星期没去跑步了。"
            }
        ],
        "category": "NGHE",
        "listenContent": ""
    },
...
]
```

### Get RAW Lesson Description
 - GET /course/{hsk}/raw-lesson/{lesson}
- reponse:
```
{
    "previousLesson": "",
    "nextLesson": "2",
    "lesson": {
        "title": "你(nǐ)好(hǎo)",
        "lessionParts": [
            {
                "part": "1",
                "description": "A：你(nǐ)好(hǎo) B：你(nǐ)好(hǎo)",
                "audio": "http://103.92.29.71:8081/audios/BH/1/01-1.mp3"
            },
            {
                "part": "2",
                "location": "",
                "description": "A：您(nín)好(hǎo) B：你(nǐ)们(men)好(hǎo)",
                "audio": "http://103.92.29.71:8081/audios/BH/1/01-2.mp3"
            },
            {
                "part": "3",
                "location": "",
                "description": "A：对(duì)不(bu)起(qǐ)！ B：没(méi)关(ɡuān)系(xi)！",
                "audio": "http://103.92.29.71:8081/audios/BH/1/01-3.mp3"
            }
        ]
    },
    "lessonForInput": {
        "title": "你(nǐ)好(hǎo)",
        "lessionParts": [
            {
                "part": "1",
                "content": "A：你好 B：你好"
            },
            {
                "part": "2",
                "content": "A：您好 B：你们好"
            },
            {
                "part": "3",
                "content": "A：对不起！ B：没关系！"
            }
        ]
    }
}
```

### Get Lesson Description
 - POST /course/{hsk}/lesson/{lesson}
- reponse:
```
{
	"previousLesson": "",
	"nextLesson": "2",
	"lesson": {
		"title": "ç®€å•çš„çˆ±æƒ…",
		"lessionParts": [
			{
				"part": "1",
				"location": "å­™æœˆå–çŽ‹é™èŠçŽ‹é™çš„ç”·æœ‹å‹",
				"description": "<strong>å­™æœˆ</strong>ï¼šå¬è¯´ä½ ç”·æœ‹å‹æŽè¿›è·Ÿä½ æ˜¯ä¸€ä¸ªå­¦æ ¡çš„ï¼Œæ˜¯ä½ åŒå­¦å—ï¼Ÿ<br/><strong>çŽ‹é™</strong>ï¼šæ˜¯çš„ï¼Œä»–å­¦çš„æ˜¯æ–°é—»ï¼Œæˆ‘å­¦çš„æ˜¯æ³•å¾‹ï¼Œæˆ‘å’Œä»–ä¸æ˜¯ä¸€ä¸ªç­ã€‚<br/><strong>å­™æœˆ</strong>ï¼šé‚£ä½ ä»¬ä¿©æ˜¯æ€Žä¹ˆè®¤è¯†çš„ï¼Ÿ<br/><strong>çŽ‹é™</strong>ï¼šæˆ‘ä»¬æ˜¯åœ¨ä¸€æ¬¡è¶³çƒæ¯”èµ›ä¸­è®¤è¯†çš„ã€‚æˆ‘ä»¬ç­è·Ÿä»–ä»¬ç­æ¯”èµ›ï¼Œä»–ä¸€ä¸ªäººè¸¢è¿›ä¸¤ä¸ªçƒï¼Œæˆ‘å¯¹ä»–å°è±¡å¾ˆæ·±ï¼ŒåŽæ¥å°±æ…¢æ…¢ç†Ÿæ‚‰äº†ã€‚<br/><strong>å­™æœˆ</strong>ï¼šä½ ä¸ºä»€ä¹ˆå–œæ¬¢ä»–ï¼Ÿ<br/><strong>çŽ‹é™</strong>ï¼šä»–ä¸ä»…è¶³çƒè¸¢å¾—å¥½ï¼Œæ€§æ ¼ä¹Ÿä¸é”™ã€‚",
				"audio": "http://103.92.29.71:8081/audios/BH/4/01-1 - GiÃ¡o trÃ¬nh chuáº©n HSK 4 - Táº­p 1.mp3"
			},
			{
				"part": "2",
				"location": "çŽ‹é™è·ŸæŽè€å¸ˆèŠå¥¹æœ‰ç»“å©šçš„äº‹æƒ…",
				"description": "<strong>çŽ‹é™</strong>ï¼šæŽè€å¸ˆï¼Œæˆ‘ä¸‹ä¸ªæœˆ5å·å°±è¦ç»“å©šäº†ã€‚<br/><strong>æŽè€å¸ˆ</strong>ï¼šä½ æ˜¯åœ¨å¼€çŽ©ç¬‘å§ï¼Ÿä½ ä»¬ä¸æ˜¯æ‰è®¤è¯†ä¸€ä¸ªæœˆã€‚<br/><strong>çŽ‹é™</strong>ï¼šè™½ç„¶æˆ‘ä»¬è®¤è¯†çš„æ—¶é—´ä¸é•¿ï¼Œä½†æˆ‘ä»Žæ¥æ²¡è¿™ä¹ˆå¿«ä¹è¿‡ã€‚<br/><strong>æŽè€å¸ˆ</strong>ï¼šä¸¤ä¸ªäººåœ¨ä¸€èµ·ï¼Œæœ€å¥½èƒ½æœ‰å…±åŒçš„å…´è¶£å’Œçˆ±å¥½ã€‚<br/><strong>çŽ‹é™</strong>ï¼šæˆ‘ä»¬æœ‰å¾ˆå¤šå…±åŒçš„çˆ±å¥½ï¼Œç»å¸¸ä¸€èµ·æ‰“çƒï¼Œå”±æ­Œï¼Œåšèœã€‚<br/><strong>æŽè€å¸ˆ</strong>ï¼šçœ‹æ¥ä½ çœŸçš„æ‰¾åˆ°é€‚åˆä½ çš„äººäº†ã€‚ç¥ä½ ä»¬å¹¸ç¦ï¼",
				"audio": "http://103.92.29.71:8081/audios/BH/4/01-2 - GiÃ¡o trÃ¬nh chuáº©n HSK 4 - Táº­p 1.mp3"
			},
			{
				"part": "3",
				"location": "é«˜è€å¸ˆå’ŒæŽè€å¸ˆèŠç»“å©šåŽçš„ç”Ÿæ´»",
				"description": "<strong>é«˜è€å¸ˆ</strong>ï¼šå¬è¯´æ‚¨è·Ÿå¦»å­ç»“å©šå¿«äºŒåå¹´äº†ï¼Ÿ<br/><strong>æŽè€å¸ˆ</strong>ï¼šåˆ°6æœˆ9å·ï¼Œæˆ‘ä»¬å°±ç»“å©šäºŒåå¹´äº†ã€‚è¿™ä¹ˆå¤šå¹´ï¼Œæˆ‘ä»¬çš„ç”Ÿæ´»ä¸€ç›´æŒºå¹¸ç¦çš„ã€‚<br/><strong>é«˜è€å¸ˆ</strong>ï¼šæˆ‘å’Œä¸ˆå¤«åˆšç»“å©šçš„æ—¶å€™ï¼Œæ¯å¤©éƒ½è§‰å¾—å¾ˆæ–°é²œï¼Œåœ¨ä¸€èµ·æœ‰è¯´ä¸å®Œçš„è¯ã€‚ä½†æ˜¯çŽ°åœ¨... ...<br/><strong>æŽè€å¸ˆ</strong>ï¼šä¸¤ä¸ªäººå…±åŒç”Ÿæ´»ï¼Œåªæœ‰æµªæ¼«å’Œæ–°é²œæ„Ÿæ˜¯ä¸å¤Ÿçš„ã€‚<br/><strong>é«˜è€å¸ˆ</strong>ï¼šæ‚¨è¯´çš„å¯¹ï¼æˆ‘çŽ°åœ¨æ¯å¤©çœ‹åˆ°çš„éƒ½æ˜¯ä»–çš„ç¼ºç‚¹ã€‚<br/><strong>æŽè€å¸ˆ</strong>ï¼šä¸¤ä¸ªäººåœ¨ä¸€èµ·æ—¶é—´é•¿äº†ï¼Œå°±ä¼šæœ‰å¾ˆå¤šé—®é¢˜ã€‚åªæœ‰æŽ¥å—äº†ä»–çš„ç¼ºç‚¹ï¼Œä½ ä»¬æ‰èƒ½æ›´å¥½åœ°ä¸€èµ·ç”Ÿæ´»ã€‚",
				"audio": "http://103.92.29.71:8081/audios/BH/4/01-3 - GiÃ¡o trÃ¬nh chuáº©n HSK 4 - Táº­p 1.mp3"
			},
			{
				"part": "4",
				"location": "çŽ‹é™è·ŸæŽè€å¸ˆèŠå¥¹æœ‰ç»“å©šçš„äº‹æƒ…",
				"description": "<strong>å¾ˆå¤šå¥³å­©å­ç¾¡æ…•æµªæ¼«çš„çˆ±æƒ…ã€‚é‚£ä»€ä¹ˆæ˜¯æµªæ¼«å‘¢ï¼Ÿã€‚å¹´è½»äººè¯´</strong>ï¼šæµªæ¼«æ˜¯å¥¹æƒ³è¦æœˆäº®æ—¶ï¼Œä½ ä¸ä¼šç»™å¥¹æ˜Ÿæ˜Ÿã€‚ä¸­å¹´äººè¯´ï¼šæµªæ¼«æ˜¯å³ä½¿æ™šä¸ŠåŠ ç­åˆ°é›¶ç‚¹ï¼Œåˆ°å®¶æ—¶ï¼Œè‡ªå·±å®¶é‡Œä¹Ÿè¿˜äº®ç€ç¯ã€‚è€å¹´äººè¯´ï¼šæµªæ¼«å…¶å®žå°±åƒæ­Œä¸­å”±çš„é‚£æ ·ï¼Œâ€œæˆ‘èƒ½æƒ³åˆ°æœ€æµªæ¼«çš„äº‹ï¼Œå°±æ˜¯å’Œä½ ä¸€èµ·æ…¢æ…¢å˜è€â€ã€‚å…¶å®žï¼Œè®©æˆ‘ä»¬æ„ŸåŠ¨çš„ï¼Œå°±æ˜¯ç”Ÿæ´»ä¸­ç®€å•çš„çˆ±æƒ…ã€‚æœ‰æ—¶å€™ï¼Œç®€å•å°±æ˜¯æœ€å¤§çš„å¹¸ç¦ã€‚",
				"audio": "http://103.92.29.71:8081/audios/BH/4/01-4 - GiÃ¡o trÃ¬nh chuáº©n HSK 4 - Táº­p 1.mp3"
			},
			{
				"part": "5",
				"location": "é«˜è€å¸ˆå’ŒæŽè€å¸ˆèŠç»“å©šåŽçš„ç”Ÿæ´»",
				"description": "è¯´åˆ°ç»“å©šï¼Œäººä»¬å°±ä¼šå¾ˆè‡ªç„¶åœ°æƒ³èµ·çˆ±æƒ…ã€‚çˆ±æƒ…æ˜¯ç»“å©šçš„é‡è¦åŽŸå› ã€‚ä½†ä¸¤ä¸ªäººå…±åŒç”Ÿæ´»ï¼Œä¸ä»…éœ€è¦æµªæ¼«çš„çˆ±æƒ…ï¼Œæ›´éœ€è¦æ€§æ ¼ä¸Šäº’ç›¸å¸å¼•ã€‚æˆ‘ä¸ˆå¤«æ˜¯ä¸ªå¾ˆå¹½é»˜çš„äººã€‚å³ä½¿æ˜¯å¾ˆæ™®é€šçš„äº‹æƒ…ï¼Œä»Žä»–å˜´é‡Œè¯´å‡ºæ¥ä¹Ÿä¼šå˜å¾—å¾ˆæœ‰æ„æ€ã€‚åœ¨æˆ‘éš¾è¿‡çš„æ—¶å€™ï¼Œä»–æ€»æ˜¯æœ‰åŠžæ³•è®©æˆ‘é«˜å…´èµ·æ¥ï¼Œè€Œä¸”ä»–çš„è„¾æ°”ä¹Ÿä¸é”™ã€‚ç»“å©šå¿«åå¹´äº†ï¼Œæˆ‘ä»¬ä¿©å‡ ä¹Žæ²¡å› ä¸ºä»€ä¹ˆäº‹çº¢è¿‡è„¸ã€‚å¾ˆå¤šäººéƒ½ç‰¹åˆ«ç¾¡æ…•æˆ‘ä»¬ã€‚",
				"audio": "http://103.92.29.71:8081/audios/BH/4/01-5 - GiÃ¡o trÃ¬nh chuáº©n HSK 4 - Táº­p 1.mp3"
			}
		]
	},
	"lessonForInput": {
		"title": "ç®€å•çš„çˆ±æƒ…",
		"lessionParts": [
			{
				"part": "1",
				"content": "<div><div class=\"quote\" id=\"content\"><span>å¬</span>\n<span>è¯´</span>\n<span>ä½ </span>\n<span>ç”·</span>\n<span>æœ‹</span>\n<span>å‹</span>\n<span>æŽ</span>\n<span>è¿›</span>\n<span>è·Ÿ</span>\n<span>ä½ </span>\n<span>æ˜¯</span>\n<span>ä¸€</span>\n<span>ä¸ª</span>\n<span>å­¦</span>\n<span>æ ¡</span>\n<span>çš„</span>\n<span>ï¼Œ</span>\n<span>æ˜¯</span>\n<span>ä½ </span>\n<span>åŒ</span>\n<span>å­¦</span>\n<span>å—</span></div><textarea id=\"input4-1-0-0\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æ˜¯</span>\n<span>çš„</span>\n<span>ï¼Œ</span>\n<span>ä»–</span>\n<span>å­¦</span>\n<span>çš„</span>\n<span>æ˜¯</span>\n<span>æ–°</span>\n<span>é—»</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>å­¦</span>\n<span>çš„</span>\n<span>æ˜¯</span>\n<span>æ³•</span>\n<span>å¾‹</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>å’Œ</span>\n<span>ä»–</span>\n<span>ä¸</span>\n<span>æ˜¯</span>\n<span>ä¸€</span>\n<span>ä¸ª</span>\n<span>ç­</span></div><textarea id=\"input4-1-0-1\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>é‚£</span>\n<span>ä½ </span>\n<span>ä»¬</span>\n<span>ä¿©</span>\n<span>æ˜¯</span>\n<span>æ€Ž</span>\n<span>ä¹ˆ</span>\n<span>è®¤</span>\n<span>è¯†</span>\n<span>çš„</span></div><textarea id=\"input4-1-0-2\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æˆ‘</span>\n<span>ä»¬</span>\n<span>æ˜¯</span>\n<span>åœ¨</span>\n<span>ä¸€</span>\n<span>æ¬¡</span>\n<span>è¶³</span>\n<span>çƒ</span>\n<span>æ¯”</span>\n<span>èµ›</span>\n<span>ä¸­</span>\n<span>è®¤</span>\n<span>è¯†</span>\n<span>çš„</span></div><textarea id=\"input4-1-0-3\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æˆ‘</span>\n<span>ä»¬</span>\n<span>ç­</span>\n<span>è·Ÿ</span>\n<span>ä»–</span>\n<span>ä»¬</span>\n<span>ç­</span>\n<span>æ¯”</span>\n<span>èµ›</span>\n<span>ï¼Œ</span>\n<span>ä»–</span>\n<span>ä¸€</span>\n<span>ä¸ª</span>\n<span>äºº</span>\n<span>è¸¢</span>\n<span>è¿›</span>\n<span>ä¸¤</span>\n<span>ä¸ª</span>\n<span>çƒ</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>å¯¹</span>\n<span>ä»–</span>\n<span>å°</span>\n<span>è±¡</span>\n<span>å¾ˆ</span>\n<span>æ·±</span>\n<span>ï¼Œ</span>\n<span>åŽ</span>\n<span>æ¥</span>\n<span>å°±</span>\n<span>æ…¢</span>\n<span>æ…¢</span>\n<span>ç†Ÿ</span>\n<span>æ‚‰</span>\n<span>äº†</span></div><textarea id=\"input4-1-0-4\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä½ </span>\n<span>ä¸º</span>\n<span>ä»€</span>\n<span>ä¹ˆ</span>\n<span>å–œ</span>\n<span>æ¬¢</span>\n<span>ä»–</span></div><textarea id=\"input4-1-0-5\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä»–</span>\n<span>ä¸</span>\n<span>ä»…</span>\n<span>è¶³</span>\n<span>çƒ</span>\n<span>è¸¢</span>\n<span>å¾—</span>\n<span>å¥½</span>\n<span>ï¼Œ</span>\n<span>æ€§</span>\n<span>æ ¼</span>\n<span>ä¹Ÿ</span>\n<span>ä¸</span>\n<span>é”™</span></div><textarea id=\"input4-1-0-6\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div>"
			},
			{
				"part": "2",
				"content": "<div><div class=\"quote\" id=\"content\"><span>æŽ</span>\n<span>è€</span>\n<span>å¸ˆ</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>ä¸‹</span>\n<span>ä¸ª</span>\n<span>æœˆ</span>\n<span>5</span>\n<span>å·</span>\n<span>å°±</span>\n<span>è¦</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>äº†</span></div><textarea id=\"input4-1-1-0\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä½ </span>\n<span>æ˜¯</span>\n<span>åœ¨</span>\n<span>å¼€</span>\n<span>çŽ©</span>\n<span>ç¬‘</span>\n<span>å§</span></div><textarea id=\"input4-1-1-1\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä½ </span>\n<span>ä»¬</span>\n<span>ä¸</span>\n<span>æ˜¯</span>\n<span>æ‰</span>\n<span>è®¤</span>\n<span>è¯†</span>\n<span>ä¸€</span>\n<span>ä¸ª</span>\n<span>æœˆ</span></div><textarea id=\"input4-1-1-2\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>è™½</span>\n<span>ç„¶</span>\n<span>æˆ‘</span>\n<span>ä»¬</span>\n<span>è®¤</span>\n<span>è¯†</span>\n<span>çš„</span>\n<span>æ—¶</span>\n<span>é—´</span>\n<span>ä¸</span>\n<span>é•¿</span>\n<span>ï¼Œ</span>\n<span>ä½†</span>\n<span>æˆ‘</span>\n<span>ä»Ž</span>\n<span>æ¥</span>\n<span>æ²¡</span>\n<span>è¿™</span>\n<span>ä¹ˆ</span>\n<span>å¿«</span>\n<span>ä¹</span>\n<span>è¿‡</span></div><textarea id=\"input4-1-1-3\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä¸¤</span>\n<span>ä¸ª</span>\n<span>äºº</span>\n<span>åœ¨</span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>ï¼Œ</span>\n<span>æœ€</span>\n<span>å¥½</span>\n<span>èƒ½</span>\n<span>æœ‰</span>\n<span>å…±</span>\n<span>åŒ</span>\n<span>çš„</span>\n<span>å…´</span>\n<span>è¶£</span>\n<span>å’Œ</span>\n<span>çˆ±</span>\n<span>å¥½</span></div><textarea id=\"input4-1-1-4\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æˆ‘</span>\n<span>ä»¬</span>\n<span>æœ‰</span>\n<span>å¾ˆ</span>\n<span>å¤š</span>\n<span>å…±</span>\n<span>åŒ</span>\n<span>çš„</span>\n<span>çˆ±</span>\n<span>å¥½</span>\n<span>ï¼Œ</span>\n<span>ç»</span>\n<span>å¸¸</span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>æ‰“</span>\n<span>çƒ</span>\n<span>ï¼Œ</span>\n<span>å”±</span>\n<span>æ­Œ</span>\n<span>ï¼Œ</span>\n<span>åš</span>\n<span>èœ</span></div><textarea id=\"input4-1-1-5\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>çœ‹</span>\n<span>æ¥</span>\n<span>ä½ </span>\n<span>çœŸ</span>\n<span>çš„</span>\n<span>æ‰¾</span>\n<span>åˆ°</span>\n<span>é€‚</span>\n<span>åˆ</span>\n<span>ä½ </span>\n<span>çš„</span>\n<span>äºº</span>\n<span>äº†</span></div><textarea id=\"input4-1-1-6\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ç¥</span>\n<span>ä½ </span>\n<span>ä»¬</span>\n<span>å¹¸</span>\n<span>ç¦</span>\n<span>ï¼</span></div><textarea id=\"input4-1-1-7\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div>"
			},
			{
				"part": "3",
				"content": "<div><div class=\"quote\" id=\"content\"><span>å¬</span>\n<span>è¯´</span>\n<span>æ‚¨</span>\n<span>è·Ÿ</span>\n<span>å¦»</span>\n<span>å­</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>å¿«</span>\n<span>äºŒ</span>\n<span>å</span>\n<span>å¹´</span>\n<span>äº†</span></div><textarea id=\"input4-1-2-0\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>åˆ°</span>\n<span>6</span>\n<span>æœˆ</span>\n<span>9</span>\n<span>å·</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>ä»¬</span>\n<span>å°±</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>äºŒ</span>\n<span>å</span>\n<span>å¹´</span>\n<span>äº†</span></div><textarea id=\"input4-1-2-1\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>è¿™</span>\n<span>ä¹ˆ</span>\n<span>å¤š</span>\n<span>å¹´</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>ä»¬</span>\n<span>çš„</span>\n<span>ç”Ÿ</span>\n<span>æ´»</span>\n<span>ä¸€</span>\n<span>ç›´</span>\n<span>æŒº</span>\n<span>å¹¸</span>\n<span>ç¦</span>\n<span>çš„</span></div><textarea id=\"input4-1-2-2\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æˆ‘</span>\n<span>å’Œ</span>\n<span>ä¸ˆ</span>\n<span>å¤«</span>\n<span>åˆš</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>çš„</span>\n<span>æ—¶</span>\n<span>å€™</span>\n<span>ï¼Œ</span>\n<span>æ¯</span>\n<span>å¤©</span>\n<span>éƒ½</span>\n<span>è§‰</span>\n<span>å¾—</span>\n<span>å¾ˆ</span>\n<span>æ–°</span>\n<span>é²œ</span>\n<span>ï¼Œ</span>\n<span>åœ¨</span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>æœ‰</span>\n<span>è¯´</span>\n<span>ä¸</span>\n<span>å®Œ</span>\n<span>çš„</span>\n<span>è¯</span></div><textarea id=\"input4-1-2-3\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä¸¤</span>\n<span>ä¸ª</span>\n<span>äºº</span>\n<span>å…±</span>\n<span>åŒ</span>\n<span>ç”Ÿ</span>\n<span>æ´»</span>\n<span>ï¼Œ</span>\n<span>åª</span>\n<span>æœ‰</span>\n<span>æµª</span>\n<span>æ¼«</span>\n<span>å’Œ</span>\n<span>æ–°</span>\n<span>é²œ</span>\n<span>æ„Ÿ</span>\n<span>æ˜¯</span>\n<span>ä¸</span>\n<span>å¤Ÿ</span>\n<span>çš„</span></div><textarea id=\"input4-1-2-4\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æ‚¨</span>\n<span>è¯´</span>\n<span>çš„</span>\n<span>å¯¹</span>\n<span>ï¼</span>\n<span>æˆ‘</span>\n<span>çŽ°</span>\n<span>åœ¨</span>\n<span>æ¯</span>\n<span>å¤©</span>\n<span>çœ‹</span>\n<span>åˆ°</span>\n<span>çš„</span>\n<span>éƒ½</span>\n<span>æ˜¯</span>\n<span>ä»–</span>\n<span>çš„</span>\n<span>ç¼º</span>\n<span>ç‚¹</span></div><textarea id=\"input4-1-2-5\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä¸¤</span>\n<span>ä¸ª</span>\n<span>äºº</span>\n<span>åœ¨</span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>æ—¶</span>\n<span>é—´</span>\n<span>é•¿</span>\n<span>äº†</span>\n<span>ï¼Œ</span>\n<span>å°±</span>\n<span>ä¼š</span>\n<span>æœ‰</span>\n<span>å¾ˆ</span>\n<span>å¤š</span>\n<span>é—®</span>\n<span>é¢˜</span></div><textarea id=\"input4-1-2-6\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>åª</span>\n<span>æœ‰</span>\n<span>æŽ¥</span>\n<span>å—</span>\n<span>äº†</span>\n<span>ä»–</span>\n<span>çš„</span>\n<span>ç¼º</span>\n<span>ç‚¹</span>\n<span>ï¼Œ</span>\n<span>ä½ </span>\n<span>ä»¬</span>\n<span>æ‰</span>\n<span>èƒ½</span>\n<span>æ›´</span>\n<span>å¥½</span>\n<span>åœ°</span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>ç”Ÿ</span>\n<span>æ´»</span></div><textarea id=\"input4-1-2-7\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div>"
			},
			{
				"part": "4",
				"content": "<div><div class=\"quote\" id=\"content\"><span>å¾ˆ</span>\n<span>å¤š</span>\n<span>å¥³</span>\n<span>å­©</span>\n<span>å­</span>\n<span>ç¾¡</span>\n<span>æ…•</span>\n<span>æµª</span>\n<span>æ¼«</span>\n<span>çš„</span>\n<span>çˆ±</span>\n<span>æƒ…</span></div><textarea id=\"input4-1-3-0\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>é‚£</span>\n<span>ä»€</span>\n<span>ä¹ˆ</span>\n<span>æ˜¯</span>\n<span>æµª</span>\n<span>æ¼«</span>\n<span>å‘¢</span></div><textarea id=\"input4-1-3-1\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"></div><textarea id=\"input4-1-3-2\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æµª</span>\n<span>æ¼«</span>\n<span>æ˜¯</span>\n<span>å¥¹</span>\n<span>æƒ³</span>\n<span>è¦</span>\n<span>æœˆ</span>\n<span>äº®</span>\n<span>æ—¶</span>\n<span>ï¼Œ</span>\n<span>ä½ </span>\n<span>ä¸</span>\n<span>ä¼š</span>\n<span>ç»™</span>\n<span>å¥¹</span>\n<span>æ˜Ÿ</span>\n<span>æ˜Ÿ</span></div><textarea id=\"input4-1-3-3\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æµª</span>\n<span>æ¼«</span>\n<span>æ˜¯</span>\n<span>å³</span>\n<span>ä½¿</span>\n<span>æ™š</span>\n<span>ä¸Š</span>\n<span>åŠ </span>\n<span>ç­</span>\n<span>åˆ°</span>\n<span>é›¶</span>\n<span>ç‚¹</span>\n<span>ï¼Œ</span>\n<span>åˆ°</span>\n<span>å®¶</span>\n<span>æ—¶</span>\n<span>ï¼Œ</span>\n<span>è‡ª</span>\n<span>å·±</span>\n<span>å®¶</span>\n<span>é‡Œ</span>\n<span>ä¹Ÿ</span>\n<span>è¿˜</span>\n<span>äº®</span>\n<span>ç€</span>\n<span>ç¯</span></div><textarea id=\"input4-1-3-4\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æµª</span>\n<span>æ¼«</span>\n<span>å…¶</span>\n<span>å®ž</span>\n<span>å°±</span>\n<span>åƒ</span>\n<span>æ­Œ</span>\n<span>ä¸­</span>\n<span>å”±</span>\n<span>çš„</span>\n<span>é‚£</span>\n<span>æ ·</span>\n<span>ï¼Œ</span>\n<span>â€œ</span>\n<span>æˆ‘</span>\n<span>èƒ½</span>\n<span>æƒ³</span>\n<span>åˆ°</span>\n<span>æœ€</span>\n<span>æµª</span>\n<span>æ¼«</span>\n<span>çš„</span>\n<span>äº‹</span>\n<span>ï¼Œ</span>\n<span>å°±</span>\n<span>æ˜¯</span>\n<span>å’Œ</span>\n<span>ä½ </span>\n<span>ä¸€</span>\n<span>èµ·</span>\n<span>æ…¢</span>\n<span>æ…¢</span>\n<span>å˜</span>\n<span>è€</span>\n<span>â€</span></div><textarea id=\"input4-1-3-5\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>å…¶</span>\n<span>å®ž</span>\n<span>ï¼Œ</span>\n<span>è®©</span>\n<span>æˆ‘</span>\n<span>ä»¬</span>\n<span>æ„Ÿ</span>\n<span>åŠ¨</span>\n<span>çš„</span>\n<span>ï¼Œ</span>\n<span>å°±</span>\n<span>æ˜¯</span>\n<span>ç”Ÿ</span>\n<span>æ´»</span>\n<span>ä¸­</span>\n<span>ç®€</span>\n<span>å•</span>\n<span>çš„</span>\n<span>çˆ±</span>\n<span>æƒ…</span></div><textarea id=\"input4-1-3-6\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æœ‰</span>\n<span>æ—¶</span>\n<span>å€™</span>\n<span>ï¼Œ</span>\n<span>ç®€</span>\n<span>å•</span>\n<span>å°±</span>\n<span>æ˜¯</span>\n<span>æœ€</span>\n<span>å¤§</span>\n<span>çš„</span>\n<span>å¹¸</span>\n<span>ç¦</span></div><textarea id=\"input4-1-3-7\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div>"
			},
			{
				"part": "5",
				"content": "<div><div class=\"quote\" id=\"content\"><span>è¯´</span>\n<span>åˆ°</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>ï¼Œ</span>\n<span>äºº</span>\n<span>ä»¬</span>\n<span>å°±</span>\n<span>ä¼š</span>\n<span>å¾ˆ</span>\n<span>è‡ª</span>\n<span>ç„¶</span>\n<span>åœ°</span>\n<span>æƒ³</span>\n<span>èµ·</span>\n<span>çˆ±</span>\n<span>æƒ…</span></div><textarea id=\"input4-1-4-0\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>çˆ±</span>\n<span>æƒ…</span>\n<span>æ˜¯</span>\n<span>ç»“</span>\n<span>å©š</span>\n<span>çš„</span>\n<span>é‡</span>\n<span>è¦</span>\n<span>åŽŸ</span>\n<span>å› </span></div><textarea id=\"input4-1-4-1\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ä½†</span>\n<span>ä¸¤</span>\n<span>ä¸ª</span>\n<span>äºº</span>\n<span>å…±</span>\n<span>åŒ</span>\n<span>ç”Ÿ</span>\n<span>æ´»</span>\n<span>ï¼Œ</span>\n<span>ä¸</span>\n<span>ä»…</span>\n<span>éœ€</span>\n<span>è¦</span>\n<span>æµª</span>\n<span>æ¼«</span>\n<span>çš„</span>\n<span>çˆ±</span>\n<span>æƒ…</span>\n<span>ï¼Œ</span>\n<span>æ›´</span>\n<span>éœ€</span>\n<span>è¦</span>\n<span>æ€§</span>\n<span>æ ¼</span>\n<span>ä¸Š</span>\n<span>äº’</span>\n<span>ç›¸</span>\n<span>å¸</span>\n<span>å¼•</span></div><textarea id=\"input4-1-4-2\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>æˆ‘</span>\n<span>ä¸ˆ</span>\n<span>å¤«</span>\n<span>æ˜¯</span>\n<span>ä¸ª</span>\n<span>å¾ˆ</span>\n<span>å¹½</span>\n<span>é»˜</span>\n<span>çš„</span>\n<span>äºº</span></div><textarea id=\"input4-1-4-3\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>å³</span>\n<span>ä½¿</span>\n<span>æ˜¯</span>\n<span>å¾ˆ</span>\n<span>æ™®</span>\n<span>é€š</span>\n<span>çš„</span>\n<span>äº‹</span>\n<span>æƒ…</span>\n<span>ï¼Œ</span>\n<span>ä»Ž</span>\n<span>ä»–</span>\n<span>å˜´</span>\n<span>é‡Œ</span>\n<span>è¯´</span>\n<span>å‡º</span>\n<span>æ¥</span>\n<span>ä¹Ÿ</span>\n<span>ä¼š</span>\n<span>å˜</span>\n<span>å¾—</span>\n<span>å¾ˆ</span>\n<span>æœ‰</span>\n<span>æ„</span>\n<span>æ€</span></div><textarea id=\"input4-1-4-4\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>åœ¨</span>\n<span>æˆ‘</span>\n<span>éš¾</span>\n<span>è¿‡</span>\n<span>çš„</span>\n<span>æ—¶</span>\n<span>å€™</span>\n<span>ï¼Œ</span>\n<span>ä»–</span>\n<span>æ€»</span>\n<span>æ˜¯</span>\n<span>æœ‰</span>\n<span>åŠž</span>\n<span>æ³•</span>\n<span>è®©</span>\n<span>æˆ‘</span>\n<span>é«˜</span>\n<span>å…´</span>\n<span>èµ·</span>\n<span>æ¥</span>\n<span>ï¼Œ</span>\n<span>è€Œ</span>\n<span>ä¸”</span>\n<span>ä»–</span>\n<span>çš„</span>\n<span>è„¾</span>\n<span>æ°”</span>\n<span>ä¹Ÿ</span>\n<span>ä¸</span>\n<span>é”™</span></div><textarea id=\"input4-1-4-5\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>ç»“</span>\n<span>å©š</span>\n<span>å¿«</span>\n<span>å</span>\n<span>å¹´</span>\n<span>äº†</span>\n<span>ï¼Œ</span>\n<span>æˆ‘</span>\n<span>ä»¬</span>\n<span>ä¿©</span>\n<span>å‡ </span>\n<span>ä¹Ž</span>\n<span>æ²¡</span>\n<span>å› </span>\n<span>ä¸º</span>\n<span>ä»€</span>\n<span>ä¹ˆ</span>\n<span>äº‹</span>\n<span>çº¢</span>\n<span>è¿‡</span>\n<span>è„¸</span></div><textarea id=\"input4-1-4-6\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div><div><div class=\"quote\" id=\"content\"><span>å¾ˆ</span>\n<span>å¤š</span>\n<span>äºº</span>\n<span>éƒ½</span>\n<span>ç‰¹</span>\n<span>åˆ«</span>\n<span>ç¾¡</span>\n<span>æ…•</span>\n<span>æˆ‘</span>\n<span>ä»¬</span></div><textarea id=\"input4-1-4-7\" class=\"input_area form-control hantu-only\" onPaste=\"return false\" placeholder=\"start typing here...\" oninput=\"Window.courseLessonComponent.processCurrentText(event.target)\"></textarea></div>"
			}
		]
	}
}
```
### get Course Sumary By
 - POST /course/getCourseSumary/{hsk}
- reponse:
```
[
	{
		"hsk": 4,
		"lesson": "1",
		"title": "ç®€å•çš„çˆ±æƒ…"
	},
	{
		"hsk": 4,
		"lesson": "2",
		"title": "çœŸæ­£çš„æœ‹å‹"
	},
	{
		"hsk": 4,
		"lesson": "3",
		"title": "ç»ç†å¯¹æˆ‘å°è±¡ä¸é”™"
	},
	{
		"hsk": 4,
		"lesson": "4",
		"title": "å¥¹æ€»æ˜¯ç¬‘ç€è·Ÿå®¢äººè¯´è¯"
	},
	{
		"hsk": 4,
		"lesson": "5",
		"title": "åªä¹°å¯¹çš„ï¼Œä¸ä¹°è´µçš„"
	},
	{
		"hsk": 4,
		"lesson": "6",
		"title": "ä¸€åˆ†é’±ä¸€åˆ†è´§"
	},
	{
		"hsk": 4,
		"lesson": "7",
		"title": "æœ€å¥½çš„åŒ»ç”Ÿæ˜¯è‡ªå·±"
	},
	{
		"hsk": 4,
		"lesson": "8",
		"title": "ç”Ÿæ´»ä¸­ä¸ç¼ºå°‘ç¾Ž"
	},
	{
		"hsk": 4,
		"lesson": "9",
		"title": "é˜³å…‰æ€»åœ¨é£Žé›¨åŽ"
	},
	{
		"hsk": 4,
		"lesson": "10",
		"title": "å¹¸ç¦çš„æ ‡å‡†"
	},
	{
		"hsk": 4,
		"lesson": "11",
		"title": "è¯»ä¹¦å¥½ï¼Œå¥½è¯»ä¹¦"
	},
	{
		"hsk": 4,
		"lesson": "12",
		"title": "ç”¨å¿ƒå‘çŽ°ä¸–ç•Œ"
	},
	{
		"hsk": 4,
		"lesson": "13",
		"title": "å–ç€èŒ¶çœ‹äº¬å‰§"
	},
	{
		"hsk": 4,
		"lesson": "14",
		"title": "ä¿æŠ¤åœ°çƒæ¯äº²"
	},
	{
		"hsk": 4,
		"lesson": "15",
		"title": "æ•™è‚²å­©å­çš„è‰ºæœ¯"
	},
	{
		"hsk": 4,
		"lesson": "16",
		"title": "ç”Ÿæ´»å¯ä»¥æ›´ç¾Žå¥½"
	},
	{
		"hsk": 4,
		"lesson": "17",
		"title": "äººä¸Žè‡ªç„¶"
	},
	{
		"hsk": 4,
		"lesson": "18",
		"title": "ç§‘æŠ€ä¸Žä¸–ç•Œ"
	},
	{
		"hsk": 4,
		"lesson": "19",
		"title": "ç”Ÿæ´»çš„å‘³é“"
	},
	{
		"hsk": 4,
		"lesson": "20",
		"title": "è·¯ä¸Šçš„é£Žæ™¯"
	},
	{
		"hsk": 4,
		"lesson": "21",
		"title": "æ–‡åŒ–"
	}
]
```
### Get number of Grammar and Manipulate part
 - GET /course/get-course-by-part-by-hsk-lesson/{hsk}/{lesson}
 - Chỉ dùng gammarPart va manipulatePart
- response:
```
[
	{"course":{"id":17,"hsk":2,"lesson":"2","title":"我每天六点起床","part":4,"grammarPart":3,"manipulatePart":0}}
]
```
### Get Grammar part
 - GET /course/v2/grammar/{hsk}/{lesson}/{part}
- response:
```
[
	{"hsk":2,"lesson":"2","part":"1","content":"\u003ch3 style\u003d\"text-align:center;\"\u003e用“是不是”的问句\u003c/h3\u003e\u003ch3 style\u003d\"text-align:center;\"\u003eCâu hỏi với是不是\u003c/h3\u003e\u003cp\u003e\u0026nbsp;\u003c/p\u003e\u003cp\u003e如果提问的人对某个事实或者情况有比较肯定的估计，为了进一步得到证实、就可以用这种疑问句提问。“是不是”一般用在谓语前面，也可以用在句首或者句尾。例如：\u003c/p\u003e\u003cp\u003eKhi đặt câu hỏi, nếu có sự phỏng đoán khá chắc chắn về một sự việc hay tình huống nào đó thì ta có thể sử dụng mẫu câu này để khẳng định điều mình suy đoán. 是不是 thường được dùng trước vị ngữ nhưng cũng có thể đứng ở đầu hay cuối câu. Ví dụ\u003c/p\u003e\u003cp\u003e\u0026nbsp;\u003c/p\u003e\u003cp\u003e（1）你很少生病、是不是喜欢运动? ~ Bạn rất ít khi bị bệnh, chắc là thích tập thể dục phải không?\u003c/p\u003e\u003cp\u003e（2）是不是明天爸爸休息? Chắc là ba ngày mai sẽ nghỉ phải không?\u003c/p\u003e\u003cp\u003e（3）我们星期一去北京、是不是? ~ Chúng ta thứ Hai đi Bắc Kinh, có phải hay không?\u003c/p\u003e"}
]

```
### Get Manipulate part (Van Dung)
 - GET /course/v2/manipulate/{hsk}/{lesson}/{part}
- response:
```
[
{"hsk":2,"lesson":"1","part":1,"content":"\u003ch3 style\u003d\"text-align:center;\"\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e\u003cstrong\u003e双人活动\u003c/strong\u003e\u003c/span\u003e\u003c/h3\u003e\u003ch3 style\u003d\"text-align:center;\"\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;\"\u003e\u003cstrong\u003eHoạt động theo cặp\u003c/strong\u003e\u003c/span\u003e\u003c/h3\u003e\u003cp\u003e\u003cspan class\u003d\"text-huge\" style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e两人一组，询问对方一天的生活。\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;\"\u003eHai người ghép thành cặp và hỏi nhau về các hoạt động thường ngày.\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cbr\u003e\u0026nbsp;\u003c/p\u003e\u003cp\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e例如：A：你每天几点吃早饭？\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;B：我......\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;A：你每天什么时候运动？\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cspan style\u003d\"background-color:transparent;color:#000000;font-family:SimSun;\"\u003e\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;\u0026nbsp;B：......\u003c/span\u003e\u003c/p\u003e\u003cp\u003e\u003cbr\u003e\u0026nbsp;\u003c/p\u003e"}
]
```
### Get User Manipulate part (Van Dung)
 - GET /course/v2/user-manipulate/{hsk}/{lesson}/{part}
- response:
```
[
{"id":5,"userId":3,"value":"\u003cp\u003e\u003cspan class\u003d\"text-huge\" style\u003d\"font-family:SimSun;\"\u003e你好 我是林国强。 我是越南人. 生活\u003c/span\u003e\u003c/p\u003e","hsk":2,"lesson":"1","part":1}
]
```
### Post User Manipulate part (Van Dung)
 - POST /course/v2/user-manipulate
 - Body:
```
{
   "hsk": 1,
   "lesson": "1",
   "part":"1",
   "value": "<p><span class="text-huge" style="font-family:SimSun;">你好 我是林国强。 我是越南人. 生活</span></p>",
}
```
- response:
```
[
]
```