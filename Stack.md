# 利用技術

## Frontend
TypeScript<br>
React<br>
Redux toolkit?<br>
Responsive: True<br>

## Backend
AWS:  API Gateway lambda<br>
DB: RDS<br>

## General(役割１)
file-upload<br>
Imagelist<br>
出席機能-Attendance check-<br>
写真アップロード(イベントページに入った人が全員見られる)<br>
ダウンロード(できれば)<br>
プレビュー(できれば)<br>
Login, Register →本当はいらない？<br>

## Admin(役割２)
deleteは自分だけ。<br>
Authenticationは必要。<br>
invitationを送る→参加可否がわかる。<br>
Login signup<br>
URL発行<br>
Members listを見る<br>

## Login、Signup(役割3)
Admin、generalのサインイン、サインアップ機能の実装<br>

DB model
user: {
isAdmin: boolean
}


member: {
name,
email
password
isAttend
}


event: {
members array
image array
}
URLを送る→参加・不参加を確定→ページに入れる
