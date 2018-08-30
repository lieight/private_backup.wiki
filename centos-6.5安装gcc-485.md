centos 6.5安装gcc 485 具体操作流程如下：

1、安装现有版本gcc

[root@thinkpadworkvm workspace_cpp]# yum install gcc gcc-c++

[root@thinkpadworkvm workspace_cpp]# gcc -v
使用内建 specs。
目标：x86_64-redhat-linux
配置为：../configure --prefix=/usr --mandir=/usr/share/man --infodir=/usr/share/info --with-bugurl=http://bugzilla.redhat.com/bugzilla --enable-bootstrap --enable-shared --enable-threads=posix --enable-checking=release --with-system-zlib --enable-__cxa_atexit --disable-libunwind-exceptions --enable-gnu-unique-object --enable-languages=c,c++,objc,obj-c++,java,fortran,ada --enable-java-awt=gtk --disable-dssi --with-java-home=/usr/lib/jvm/java-1.5.0-gcj-1.5.0.0/jre --enable-libgcj-multifile --enable-java-maintainer-mode --with-ecj-jar=/usr/share/java/eclipse-ecj.jar --disable-libjava-multilib --with-ppl --with-cloog --with-tune=generic --with-arch_32=i686 --build=x86_64-redhat-linux
线程模型：posix
gcc 版本 4.4.7 20120313 (Red Hat 4.4.7-23) (GCC) 
[root@thinkpadworkvm workspace_cpp]# g++ -v
使用内建 specs。
目标：x86_64-redhat-linux
配置为：../configure --prefix=/usr --mandir=/usr/share/man --infodir=/usr/share/info --with-bugurl=http://bugzilla.redhat.com/bugzilla --enable-bootstrap --enable-shared --enable-threads=posix --enable-checking=release --with-system-zlib --enable-__cxa_atexit --disable-libunwind-exceptions --enable-gnu-unique-object --enable-languages=c,c++,objc,obj-c++,java,fortran,ada --enable-java-awt=gtk --disable-dssi --with-java-home=/usr/lib/jvm/java-1.5.0-gcj-1.5.0.0/jre --enable-libgcj-multifile --enable-java-maintainer-mode --with-ecj-jar=/usr/share/java/eclipse-ecj.jar --disable-libjava-multilib --with-ppl --with-cloog --with-tune=generic --with-arch_32=i686 --build=x86_64-redhat-linux
线程模型：posix
gcc 版本 4.4.7 20120313 (Red Hat 4.4.7-23) (GCC) 
[root@thinkpadworkvm workspace_cpp]# 


2、安装附加包

yum install -y gcc texinfo-tex flex zip libgcc.i386 glibc-devel.i386
 

3、下载gcc-4.8.5 源码包

[root@thinkpadworkvm gcc485]# pwd
/home/lgh/tools/gcc485
[root@thinkpadworkvm gcc485]# wget ftp://ftp.gnu.org/gnu/gcc/gcc-4.8.5/gcc-4.8.5.tar.gz
[root@thinkpadworkvm gcc485]# ll
总用量 108368
-rw-r--r-- 1 root root 110966373 7月   5 09:29 gcc-4.8.5.tar.gz
[root@thinkpadworkvm gcc485]# 
[root@thinkpadworkvm gcc485]# tar zxvf gcc-4.8.5.tar.gz 
[root@thinkpadworkvm gcc485]# ll
总用量 108372
drwxr-xr-x 33 16446 ftp       4096 6月  23 2015 gcc-4.8.5
-rw-r--r--  1 root  root 110966373 7月   5 09:29 gcc-4.8.5.tar.gz
 

4、下载依赖库

[root@thinkpadworkvm gcc485]# cd gcc-4.8.5
[root@thinkpadworkvm gcc-4.8.5]# cd contrib/
[root@thinkpadworkvm contrib]# ./download_prerequisites 


这个脚本用来下载和安装三个依赖库，如果服务器下载失败，可以根据脚本里面的命令手动下载上传到服务器再解压。

下载一直不成功，通过网络查找，找到了三个需要的文件，从百度网盘上面下载三个文件，放入到
/home/lgh/tools/gcc485/gcc-4.8.5/contrib
然后在修改脚本文件：

[root@thinkpadworkvm contrib]# pwd
/home/lgh/tools/gcc485/gcc-4.8.5/contrib
[root@thinkpadworkvm contrib]# cp /root/Downloads/mpfr-2.4.2.tar.bz2 /root/Downloads/mpc-0.8.1.zip /root/Downloads/gmp-4.3.2.tar.bz2 .
[root@thinkpadworkvm contrib]# ll gmp* mpc* mpfr*
-rw-r--r-- 1 root root 1897483 7月 5 10:14 gmp-4.3.2.tar.bz2
-rw-r--r-- 1 root root 683899 7月 5 10:14 mpc-0.8.1.zip
-rw-r--r-- 1 root root 1077886 7月 5 10:14 mpfr-2.4.2.tar.bz2
[root@thinkpadworkvm contrib]#

修改脚本文件：


[root@thinkpadworkvm contrib]# vi download_prerequisites

 

MPFR=mpfr-2.4.2
GMP=gmp-4.3.2
MPC=mpc-0.8.1

#wget ftp://gcc.gnu.org/pub/gcc/infrastructure/$MPFR.tar.bz2 || exit 1
#wget ftp://gcc.gnu.org/pub/gnu/mpfr/$MPFR.tar.bz2 || exit 1
tar xjf $MPFR.tar.bz2 || exit 1
ln -sf $MPFR mpfr || exit 1

#wget ftp://gcc.gnu.org/pub/gcc/infrastructure/$GMP.tar.bz2 || exit 1
#wget ftp://gcc.gnu.org/pub/gun/gmp/$GMP.tar.bz2 || exit 1
tar xjf $GMP.tar.bz2 || exit 1
ln -sf $GMP gmp || exit 1

#wget ftp://gcc.gnu.org/pub/gcc/infrastructure/$MPC.tar.gz || exit 1
#wget ftp://gcc.gnu.org/pub/gnu/mpc/$MPC.tar.gz || exit 1
#tar xzf $MPC.tar.gz || exit 1
unzip $MPC.zip || exit 1
ln -sf $MPC mpc || exit 1

#rm $MPFR.tar.bz2 $GMP.tar.bz2 $MPC.tar.gz || exit 1
rm $MPFR.tar.bz2 $GMP.tar.bz2 $MPC.zip || exit 1

：wq

 

[root@thinkpadworkvm contrib]# ./download_prerequisites

5、安装三个依赖软件包

[root@thinkpadworkvm gmp-4.3.2]# pwd
/home/lgh/tools/gcc485/gcc-4.8.5/contrib/gmp-4.3.2

[root@thinkpadworkvm gmp-4.3.2]# ./configure --prefix=/usr/local/gmp-4.3.2

[root@thinkpadworkvm gmp-4.3.2]# make && make install

[root@thinkpadworkvm gmp-4.3.2]# cd ../mpfr-2.4.2/
[root@thinkpadworkvm mpfr-2.4.2]# pwd
/home/lgh/tools/gcc485/gcc-4.8.5/contrib/mpfr-2.4.2
[root@thinkpadworkvm mpfr-2.4.2]# ./configure --prefix=/usr/local/mpfr-2.4.2 --with-gmp=/usr/local/gmp-4.3.2
[root@thinkpadworkvm mpfr-2.4.2]# make && make install
[root@thinkpadworkvm gmp]# cd ../mpc-0.8.1

[root@thinkpadworkvm mpc-0.8.1]# pwd
/home/lgh/tools/gcc485/gcc-4.8.5/contrib/mpc-0.8.1
[root@thinkpadworkvm mpc-0.8.1]# ./configure --prefix=/usr/local/mpc-0.8.1 --with-gmp=/usr/local/gmp-4.3.2 --with-mpfr=/usr/local/mpfr-2.4.2

[root@thinkpadworkvm mpc-0.8.1]# make && make install




6、编译安装


[root@thinkpadworkvm gcc-4.8.5]# pwd
/home/lgh/tools/gcc485/gcc-4.8.5

[root@thinkpadworkvm gcc-4.8.5]# export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/local/mpc-0.8.1/lib:/usr/local/gmp-4.3.2/lib:/usr/local/mpfr-2.4.2/lib
 

[root@thinkpadworkvm gcc-4.8.5]# ./configure --prefix=/usr/local/gcc-4.8.5 -enable-threads=posix -disable-checking -disable-multilib -enable-languages=c,c++ --with-gmp=/usr/local/gmp-4.3.2 --with-mpfr=/usr/local/mpfr-2.4.2 --with-mpc=/usr/local/mpc-0.8.1 --with-mpc=/usr/local/mpc-0.8.1

[root@thinkpadworkvm gcc-4.8.5]# make && make install



7、将新版本的gcc加入命令搜索路径中


[root@workvm bin]# pwd
/usr/bin
[root@workvm bin]# mv gcc gcc447
[root@workvm bin]# mv g++ g++447
[root@thinkpadworkvm gcc-4.8.5]#ln -s /usr/local/gcc-4.8.5/bin/gcc /usr/bin/gcc
[root@thinkpadworkvm gcc-4.8.5]#ln -s /usr/local/gcc-4.8.5/bin/g++ /usr/bin/g++
8、添加环境变量

[root@thinkpadworkvm gcc-4.8.5]#vi /etc/profile

添加如下代码：

# gcc 
LD_LIBRARY_PATH=:/usr/local/mpc-0.8.1/lib:/usr/local/gmp-4.3.2/lib:/usr/local/mpfr-2.4.2/lib:/usr/local/gcc-4.8.5/lib:${LD_LIBRARY_PATH}

export LD_LIBRARY_PATH



===============================================================
通过yum安装各个版本的gcc

gcc 4.8.2 安装

curl -Lks http://www.hop5.in/yum/el6/hop5.repo > /etc/yum.repos.d/hop5.repo
yum install gcc gcc-g++
gcc --version

gcc 4.9 安装

yum install centos-release-scl
yum install devtoolset-3-toolchain
scl enable devtoolset-3 bash
gcc --version

gcc 5.2 安装

yum install centos-release-scl
yum install devtoolset-4-toolchain
scl enable devtoolset-4 bash
gcc --version

scl enable devtoolset-3 bash只是临时覆盖系统原有的GCC引用，如果想永久覆盖，可在root/.bashrc文件中添加source /opt/rh/devtoolset-3/enable