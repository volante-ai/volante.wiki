## Serch Parameter
- current location
- prefecture
- city
- START_DATETIME from
- START_DATETIME to

## Schedule table API ( Server side <--> database )

| INPUT                        | OUTPUT          | CONDITION                                                   | REMARKS                           |
| ---------------------------- | --------------- | ----------------------------------------------------------- | --------------------------------- |
| no conditions                | SCHEDULE OBJECT | none                                                        | -                                 |
| NAME_ID                      | SCHEDULE OBJECT | id = input.id                                               | -                                 |
| DATE                         | SCHEDULE OBJECT | START_DATETIME is between (input.DATE) and (input.DATE + 1) | -                                 |
| starttime_from, starttime_to | SCHEDULE OBJECT | input.starttime_from < START_DATETIME < input.starttime_to  | necessity consideration requireed |
| city                         | SCHEDULE OBJECT | city = input.city                                           | -                                 |




## SCHEDULE Table

| ID(NUM15)   | NAME_ID(VARCHAR30) | START_TIME(TIMESTAMP) | END_TIME(TIMESTAMP) | LATITUDE(VARCHAR20) | LONGITUDE(VARCHAR20) | PREFECTURE(VARCHAR20) | CITY(VARCHAR20) |
| ----------- | ------------------ | --------------------- | ------------------- | ------------------- | -------------------- | --------------------- | --------------- |
| 00000000001 | 新宿 JAZZ BAR      | 2018/10/21 19:00:00   | 2018/10/21 21:00:00 | XX.XXX.XXX.XX       | XX.XXX.XXX.XX        | 東京                  | 墨田区          |

- 型名はMYSQLの型名と一致しているかわからないけど以下に対応するものを設定する
  - NUMは数値
  - VARCHARは文字列
  - TIMESTAMPはに日時
- データの持ち方
  - その日のデータしか持たない
  - 過去のデータは別のところに退避するか完全削除
- 日が変わる時にアップデートする
- 未来の日付のデータは今回のスコープに含めない

## notes
- current_location Serch
  - 初期表示される画面内の店しか取得しないようにする。
