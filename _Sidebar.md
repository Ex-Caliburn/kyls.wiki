user/getPostgraduateInfo 获取研究生列表信息 根据询问问题类型

POST
请求参数
{
	"scienceId":1,
	"pageSize":10,
	"pageNum":1
}
返回数据：
{
    "code": 0,
    "error": "",
    "data": [
        {
            "userId": 1,
            "schoolName": "北京大学",
            "majorName": "哲学\t010100",
            "grade": 1,
            "cost": null,
            "creditScore": 10,
            "avgAnswerTime": 0
        }
    ]
}


