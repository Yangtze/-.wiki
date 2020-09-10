`# encodeing:utf-8`
`import requests`

`def send(info):`
    `headers = {'Content-Type': 'application/json'}`
    `data = {"msgtype": "text", "text": {"content": info}}`
    `url = "webhook地址"`
    `requests.post(url, json=data, headers=headers)`

`def get_weather_json():`
    `a = requests.get('天气api接口')`
    `a.encoding = 'utf-8'`
    `return a.json()`

`if __name__ == '__main__':`
    `json = get_weather_json()['data'][1]`
    `data = json['date']`
    `week = json['week']`
    `weather = json['wea']`
    `high_tem = json['tem1']`
    `low_tem = json['tem2']`
    `purple = json['index'][0]['level']`
    `cloth = json['index'][3]['level']`
    `air = json['index'][-1]['level']`
    `info = f'明天是{data}，{week}，天气{weather}\n最低气温{low_tem}，最高气温{high_tem}\n紫外线强度：{purple}\n穿衣指数：{cloth}\n空气质量：{air}'`
    `send(info)`