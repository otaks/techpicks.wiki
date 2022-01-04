```
Post
	post_id
	記事タイトル
	ディスクリプション
	pick数
	PV数
	comment_id(FK)
	user_id(FK)
	URL

Comment
	comment_id
	post_id(FK)
	user_id(FK)
	内容
	like数
	一つ上のcomment_id

User
	user_id
	icon_path
```