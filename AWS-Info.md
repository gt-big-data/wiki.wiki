[Log in with your credentials for GT big data here](https://gtbigdata.signin.aws.amazon.com/console). If you don't have them, ask^^

## Using EMR with MRJob

First, install MRJob
pip install mrjob

Then, [Create a key pair that will let you spin up ec2 instances](http://docs.aws.amazon.com/gettingstarted/latest/wah/getting-started-create-key-pair.html)

Next, create a config file for MRJob. Save it as `~/.mrjob.conf`
```
runners:
  emr:
    aws_access_key_id: << YOUR ACCESS KEY >>>
    aws_secret_access_key: << YOUR SECRET KEY >>
    aws_region: us-east-1
    ec2_key_pair: << The name of the ec2 key pair you created in the previous step (keypair) >>
    ec2_key_pair_file: << The absolute path + filename of the keypair on your local machine (/home/you/keypair.pem)>>
    ec2_instance_type: m1.medium
    num_ec2_instances: 10

    s3_log_uri: s3://gt-big-data-club/logs
    s3_scratch_uri: s3://gt-big-data-club/tmp/

    # Less important
    base_tmp_dir: /tmp
    cmdenv:
      TZ: America/Chicago

  local:
    base_tmp_dir: /tmp
```

Then, to run the job in EMR with input and output from s3, you can do this:
```
python <myMRJob.py> -r emr s3://gt-big-data-club/<path/to/myInputFile.txt> --output-dir=s3://gt-big-data-club/<my-output-dir> --no-output
```

## Using EMR Command Line Interface

EMR stands for Elastic MapReduce. We use EMR to run hadoop jobs on large datasets.

It is actually pretty simple. Follow instructions here: http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-cli-install.html

1.  The EMR CLI requires Ruby 1.8.7. This is an old version (current is 2.1). For easy installation and management of these different versions, you can use Ruby Version Manager. See http://rvm.io/rvm/install

To install RVM, run this in your terminal:

```
$ curl -sSL https://get.rvm.io | bash -s stable
```

Afterwards, add the following line to your ``.bashrc`` or ``.zshrc`` to activate rvm

```
source ~/.rvm/scripts/rvm
```

Open a new terminal and type in ``rvm`` to make sure everything is working correctly.

To install / use ruby 1.8.7 run

```
$ rvm install 1.8.7-p374
$ rvm use 1.8.7-p374@emr-cli --create
```

Then if you type ``ruby -v`` you should get ``1.8.7-p374``

2. You must fill in credentials.json for requires several fields.
*   access_id / private_key are in a credentials.csv file. Either you or Patrick have it. Ask if you can't find it.
*   key-pair / key-pair-file: create a key-pair file via http://docs.aws.amazon.com/IAM/latest/UserGuide/ManagingUserCerts.html (note: you probably already have openssl if you have linux). You must '''give the pem file to Patrick''' so we can associate it with your user account.
*   Use "log_uri": "s3://gt-big-data-club/logs",
*   Use "region": "us-east-1"

A good way to test out if EMR will work for you is to do this tutorial with Google NGrams. https://aws.amazon.com/articles/5249664154115844
