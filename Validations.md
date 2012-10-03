
Annotation | Arguments |  Description 
---------|--------|--------
@Required | |文字列が空白文字でない、またはnullでないことを検証する
@Length | min = 0, max = Integer.MAX_NUM|文字列の長さがmin以上max以下かどうかを検証する
@Range | min = Double.NEGATIVE_INFINITY, max = Double.POSITIVE_INFINITY|数値がmin以上max以下かどうかを検証する
@Accepted | |値が真かどうか検証する
@Email | |文字列がEmail形式かどうか検証する
@Unique | |値がユニークかどうか検証する
@NumberEnum | value |数値配列valueに含まれているかどうかを検証する
@StringEnum | value |文字列配列valueに含まれているかどうかを検証する
@Format| value |正規表現valueにマッチするかどうかを検証する
@Confirmation| value = "" |指定したフィールド名+Confirmationのフィールドの値とと同じ値が格納されているかどうか検証する

- message
- on

###カスタムバリデーション作成方法

TODO