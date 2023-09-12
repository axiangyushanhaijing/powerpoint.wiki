### jtreg 使用指导
* 1、下载jtreg 源码
`wget https://builds.shipilev.net/jtreg/jtreg4.2-b16.zip`--此处注意版本
解压，注意不要解压至于jdk的源码目录下，新建一个目录，例如：~/temp-jtreg
* 2、配置jtreg相关路径

`export JT_HOME="/home/zhangxiang/zx_temp/jtreg"`

`export JT_JAVA="/home/zhangxiang/jdk8u/build/linux-riscv64-normal-core-release/jdk/bin/java-bak"`

`export JAVA_HOME="/home/zhangxiang/jdk-bin/jdk-21"`---此处注意jdk的版本，已知jdk8u382-b05无法成功运行，会报出“Cannot determine version of java to run jtreg”错误

添加环境变量：
`export PATH="$JAVA_HOME/bin:$PATH`

* make images

在linux-riscv64-normal-core-release下make images
* 进一步包裹
新建prepare.sh脚本，make images后执行（注意执行路径）
```
#!/bin/sh

sysroot=/home/zhangxiang/riscv64/sysroot
QEMU=/home/zhangxiang/openEuler/qemu-8.0.2/build/qemu-riscv64
JAVA_HOME=/home/zhangxiang/jdk8u/build/linux-riscv64-normal-core-release/images/j2sdk-image

cd $JAVA_HOME/bin
for i in `ls|grep -v "\-bak$"`
do 
    if [ -f $i ]
    then
        if [ -f ${i}-bak ]
        then 
            continue
        fi
    echo $i
        mv $i ${i}-bak
        echo "#!/bin/sh" > ${i}
        echo "export JAVA_HOME=$JAVA_HOME" >> ${i}
        echo "$QEMU -L $sysroot \$JAVA_HOME/bin/${i}-bak \"\$@\"" >> ${i}
        chmod +x ${i}
    fi
done
```
* 执行命令
 注意此时是交叉编译，在jdk8u/test目录下
```
/home/zhangxiang/zx_temp/jtreg/bin/jtreg \
-othervm \
-v:fail,error,summary \
-retain:fail,error \
-ignore:quiet \
-timeoutFactor:1 \
-w:/home/zhangxiang/jdk8u/jtreg-temp/JTreport \
-jdk:/home/zhangxiang/jdk8u/build/linux-riscv64-normal-core-release/images/j2sdk-image \
-vmoption:-Xmx1024m \
/home/zhangxiang/jdk8u/jdk/test/:jdk_tier1
```
timeoutFactor:1---此参数可以修改

