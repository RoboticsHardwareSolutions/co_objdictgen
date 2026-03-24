FROM ubuntu:16.04

LABEL "RHS"="Robotics Hardware Solutions"
LABEL description="Image for CAN Open dictionary editor"
LABEL maintainer="doc.pillman@icloud.com"

RUN apt-get update

RUN apt-get install -y --no-install-recommends\
    cmake\
    python-wxgtk3.0\
    python2.7-minimal\
    python-pip\
    wget\
    unzip\
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Install wxpython for graphical interface and prerequsities
RUN pip --disable-pip-version-check install attrdict pillow==3.4 wxpython

# Download the object disctionary editor & generator
RUN wget https://gitlab.com/RoboticsHardwareSolutions/canopen/co_objdictgen/-/archive/master/co_objdictgen-master.zip \
    && unzip co_objdictgen-master.zip \
    && rm co_objdictgen-master.zip

WORKDIR /co_objdictgen-master

RUN tar -xzf Gnosis*.tar.gz
RUN cd Gnosis*\
    && python2.7 setup.py install\
    && cd -

WORKDIR /workdir

ENTRYPOINT [ "python2.7", "/co_objdictgen-master/objdictedit.py" ]
