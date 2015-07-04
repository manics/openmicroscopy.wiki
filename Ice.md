## Install Ice 3.6 Python on CentOS 6/7

    yum install -y epel-release
    yum install -y gcc-c++ python-pip python-devel openssl-devel bzip2-devel
    pip install zeroc-ice


## Install Ice 3.6 Python on Anaconda

    yum install -y gcc-c++ openssl-devel bzip2-devel
    /opt/anaconda/bin/conda install -y pip
    /opt/anaconda/bin/pip install zeroc-ice
