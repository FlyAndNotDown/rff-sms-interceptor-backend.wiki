# `${commonUrlPrefix}/phone`
## GET - 0
入参：
* `type` : `{'numbers'}`
* `warningNum`: `{number}`

出参：
* `{{ numbers: [] }}`

描述：根据规定的危险举报次数，返回超过该举报次数的所有手机号

## GET - 1
入参：
* `type` : `{'blockNum'}`
* `number` : `{string}`

出参：
* `{{ blockNum: number }}`

描述：根据传入的手机号，查询其被举报的次数

## PUT
入参：
* `number` : `{string}`

出参：
* `{{ success: boolean }}`

描述：举报某个手机号，使其被举报次数自增