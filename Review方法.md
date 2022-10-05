## review手順
### reviewしたいブランチがあるか確認する
- `git branch -a`<br/>
![image](https://user-images.githubusercontent.com/50622120/193941046-168df247-5893-4da9-a794-eda0cebc9967.png)

### reviewするブランチに移動する
- `git checkout remotes/review-branch`
- `git branch`<br>
![image](https://user-images.githubusercontent.com/50622120/193944348-24cdde16-6ed6-4110-85a3-dc8a44f9ac2a.png)

### reivewする内容
- pull requestに書いてある確認すること
- 全体的なコードと一貫性があるか
- 自分ならコーディングするか

### もしreview中に追加でcommitされたら
これで最新版のブランチになる<br>
`git pull origin review-branch`

## review手順2

### reviewしたいブランチがあるか確認する
- `git branch -a`

![image](https://user-images.githubusercontent.com/50622120/193941046-168df247-5893-4da9-a794-eda0cebc9967.png)

### ブランチがなければfetchする
- `git fetch`

### reviewするブランチに移動する
- `git switch dev/issue999`

![image](https://user-images.githubusercontent.com/50622120/193944348-24cdde16-6ed6-4110-85a3-dc8a44f9ac2a.png)
