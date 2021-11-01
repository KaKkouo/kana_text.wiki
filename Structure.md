# class KanaText(Text)

注意）2021-11-01現在は結構古い情報になってしまっている。

## data structure
### ex. KanaText('かな|用語^11')

 - object[0]: '用語'
 - object[1]: 'かな'
 - object['ruby']: 'specific'
 - object['option']: '11'

### ex. KanaText('かな|用語^')

 - object[0]: '用語'
 - object[1]: 'かな'
 - object['ruby']: 'on'
 - object['option']: T.B.D.

### ex. KanaText('かな|用語')

 - object[0]: '用語'
 - object[1]: 'かな'
 - object['ruby']: ''. means 'off'.
 - object['option']: T.B.D.

### ex. KanaText('用語')

 - object[0]: '用語'
 - object[1]: ''
 - object['ruby']: ''. means 'off'.
 - object['option']: T.B.D.

# 以上