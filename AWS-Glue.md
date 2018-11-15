架构  
![架构](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/images/HowItWorks-overview.png)

半结构化架构转换为关系架构  
![半结构化架构转换为关系架构](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/images/HowItWorks-schemaconversion.png)

基本工作流程和步骤  
![基本工作流程和步骤](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/images/AuthorJob-overview.png)

![ ETL 工作流程](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/images/MonitorJobRun-overview.png)
[AWS Glue](https://docs.aws.amazon.com/ja_jp/glue/latest/dg/what-is-glue.html)
<pre>
在 AWS Glue 数据目录 中定义表

当爬网程序检测到表元数据的更改时，将会在 AWS Glue 数据目录 中创建表的新版本。您可以比较表的当前和过去版本。
表的架构包含其结构。您还可以编辑架构以创建表的新版本
表的历史记录也保留在 Data Catalog 中。您可以查找作业的名称、运行时间、添加了多少行以及作业运行了多长时间。
ETL 作业使用的架构版本也保存在历史记录中。 

以下所有条件都必须为 true，AWS Glue 才能为 Amazon S3 文件夹创建分区表：
文件的架构类似，由 AWS Glue 确定。
文件的数据格式是相同的。
文件的压缩格式是相同的

您的爬网程序使用 AWS Identity and Access Management (IAM) 权限角色来访问您的数据存储和 Data Catalog。
传递给爬网程序的角色必须有权访问网络爬取的 Amazon S3 路径和 Amazon DynamoDB 表。




</pre>

[使用包含和排除模式](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/add-crawler.html)


[配置爬网程序](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/crawler-configuration.html)

[AWS Glue 中的内置分类器] (https://docs.aws.amazon.com/zh_cn/glue/latest/dg/add-classifier.html)



[编写 JSON 自定义分类器](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/custom-classifier.html#custom-classifier-json)


[使用 AWS CloudFormation 模板填充数据目录](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/populate-with-cloudformation-templates.html)

[开发终端节点教程](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/dev-endpoint-tutorial-prerequisites.html)
您的 Python 脚本必须针对 Python 2.7，因为 AWS Glue 开发终端节点还不支持 Python 3。

[ETL 脚本编程](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/aws-glue-programming.html)

[AWS Glue API](https://docs.aws.amazon.com/zh_cn/glue/latest/dg/aws-glue-api.html)

<pre>
将 Python 和 AWS Glue 一起使用
install:
python2.7
aws cli
AWS SDK for Python (Boto 3)

在 AWS Glue 中传递和访问 Python 参数:key-value形(JSONに変換し易いため)

只要是用纯 Python 编写的，就可以将 Python 扩展模块和库与您的 AWS Glue ETL 脚本一起使用。
C 库 (如 pandas) 目前不受支持，用其他语言编写的扩展也不受支持。 

#1.创建 AWS Glue 客户端的实例
import boto3
glue = boto3.client(service_name='glue', region_name='us-east-1',
              endpoint_url='https://glue.us-east-1.amazonaws.com')

#2.创建作业。您必须使用 glueetl 作为名称的 ETL 命令，如以下代码所示
myJob = glue.create_job(Name='sample', Role='Glue_DefaultRole',
                          Command={'Name': 'glueetl',
                                   'ScriptLocation': 's3://my_script_bucket/scripts/my_etl_script.py'}
                                   
#3.启动JOB
myNewJobRun = glue.start_job_run(JobName=myJob['Name'])

#4.获取作业状态
status = glue.get_job_run(JobName=myJob['Name'], RunId=myNewJobRun['JobRunId'])
print status['myNewJobRun']['JobRunState']
</pre>
EC2（Zeppelin）インスタンスが AWS Glueを利用するロール（AWSGlueForEC2Role）を作成します。このロールは AWS Glue サービスが実行やリソースにアクセスするための権限を指定します。
AwsGlueServiceRole
AwsGlueServiceNotebookRole

Red shift DBにアクセスしたい場合、Redshiftに対するアクセス権限をAWS Glue Serviceに付与  
![IAMポリシー](https://cdn-ssl-devio-img.classmethod.jp/wp-content/uploads/2017/09/AWS-Glue-IAM-Permission-Setting.png)

![IAM](https://cdn-ssl-devio-img.classmethod.jp/wp-content/uploads/2017/09/PopulateCatalog-vpc-endpoint.png)
![security group](https://cdn-ssl-devio-img.classmethod.jp/wp-content/uploads/2017/09/aws-glue-security-group-setting1.png)


