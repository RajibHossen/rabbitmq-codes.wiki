To install RabbitMQ in centos 7.3, follow this

Download RabbitMQ rpm from official site - https://www.rabbitmq.com/download.html

Login as root and Enable epel repository
    
    # yum install epel-release

Install erlang as rabbitmq is written in erlang.

    # yum install erlang

now, for signing key
    
    # rpm --import https://www.rabbitmq.com/rabbitmq-release-signing-key.asc

Now install rabbitmq using the downloaded rpm

    # yum install rabbitmq-server-3.6.5-1.noarch.rpm

After successfull installation, enable the rabbitmq server

    # systemctl enable rabbitmq-server.service

and start it

    # systemctl start rabbitmq-server.service

Setup is complete, run below command for cluster status
    
    # rabbitmqctl cluster_status
