#### 调试jvm
jvm可通过配置 参数“-Djavax.net.debug”来打印出详细的异常日志。特别是ssl,notword等信息。  
java -Djavax.net.debug=all,SSL,handshake,data,trustmanager  
