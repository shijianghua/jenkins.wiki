11111
```plantuml
@startuml 短信验证流程
actor 用户 as u
participant 前端 as f
participant 业务服务 as s
participant 短信服务 as m #99FF99
database Redis as d
participant 阿里云短信 as a
u -> f: 访问界面
u -> f: 输入手机号\n获取验证码
f -> m: 请求验证码
m -> m: 参数校验
m -> d: 分钟级流控检测
d --> m: 检测结果

alt 1分钟内存在发送记录
    m --> f: 无法发送
    f --> u: 显示错误信息
else 无发送记录
    m -> a: 调用接口发送短信
    a --> m: 是否发送成功
    
    alt 发送失败
    m --> f: 发送失败
    f --> u: 显示错误信息
    else 发送成功
    m -> d: 记录验证码
    a -> u: 验证码短信
    m --> f: 发送成功
    f --> u: 显示提示信息
    u -> f: 输入验证码
    f -> s: 提交
    s -> m: 校验验证码
    m -> d: 匹配验证码
        alt 验证码不匹配
            d --> m: 验证码不匹配
            m --> s: 校验失败
            s --> f: 无效的验证码
            f --> u: 显示错误信息
        else 验证码匹配
            d -> d: 删除验证码
            d --> m: 验证码匹配
            m --> s: 校验成功
            s -> s: 处理后续业务
            s --> f: 处理结果
            f --> u: 界面导向
        end
    end

end

@enduml
```
11111
