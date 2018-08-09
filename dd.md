#!/bin/sh	
	
#TOP=/CP1/appl/home2/secp/bat	
TOP=/PZ2/mdb1/home/aplpz219/bat	
#EDI=/CP1/appl/home2/secp/HECPEDI/1.0.0	
EDI=/PZ2/mdb1/home/aplpz219/HECPEDI/1.0.0	
#EDISON=/CP1/appl/home2/secp/HEDISON	
EDISON=/PZ2/mdb1/home/aplpz219/HEDISON	
	
#HOME=/CP1/appl/home2/secp	
HOME=/PZ2/mdb1/home/aplpz219	
#PATH=.:/bin:/usr/sbin:/opt/SUNWspro/WS6U2/bin:/usr/bin:/usr/ccs/bin:/usr/ucb:/etc:/usr/local/bin:/opt/SUNWspro/WS6U2/bin:/CP1/oracp101/R817/app/oracle/product/8.1.7/bin:/CP1/appl/home2/secp/software/apl/j2sdk/j2sdk1.4.2_08/bin:/CP1/appl/home2/secp/software/apl/perl/ActivePerl-5.6.1.638/perl/bin:/CP1/appl/home2/secp/software/apl/tomcat/jakarta-tomcat-5.0.28/bin:/CP1/appl/home2/secp/software/apl/ant/apache-ant-1.6.5/bin:/CP1/appl/home2/secp/software/apl/apache2/bin	
PATH=.;/bin;/usr/sbin;/opt/SUNWspro/WS6U2/bin;/usr/bin;/usr/ccs/bin;/usr/ucb;/etc;/usr/local/bin;/opt/SUNWspro/WS6U2/bin;/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/bin;/PZ2/mdb1/home/aplpz219/jdk1.8.0_162/bin;	
LOGNAME=aplcp124	
HZ=100	
TERM=vt100	
TZ=Japan	
SHELL=/bin/csh	
MAIL=/var/mail/aplcp124	
LANG=ja	
_DVFS_RECONFIG=YES	
PWD=/CP1/appl/home2/secp/tmp	
USER=aplcp124	
EDITOR=/usr/bin/vi	
VISUAL=/usr/bin/vi	
#LD_LIBRARY_PATH=/CP1/oracp101/R817/app/oracle/product/8.1.7/lib:/CP1/oracp101/R817/app/oracle/product/8.1.7/jdbc/lib:/usr/ucb/lib:/usr/dt/lib:/usr/ccs/lib:/opt/SUNWspro/WS6U2/bin/../lib:/usr/lib:/usr/ucblib	
LD_LIBRARY_PATH=/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/lib:/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/jdbc/lib:/usr/ucb/lib:/usr/dt/lib:/usr/ccs/lib:/opt/SUNWspro/WS6U2/bin/../lib:/usr/lib:/usr/ucblib	
MANPATH=/usr/man	
#JAVA_HOME=/CP1/appl/home2/secp/software/apl/j2sdk/j2sdk1.4.2_08	
JAVA_HOME=/PZ2/mdb1/home/aplpz219/software/apl/jdk/jdk1.8.0_162	
#PERL_HOME=/CP1/appl/home2/secp/software/apl/perl/ActivePerl-5.6.1.638/perl	
#TOM_HOME=/CP1/appl/home2/secp/software/apl/tomcat/jakarta-tomcat-5.0.28	
#ANT_HOME=/CP1/appl/home2/secp/software/apl/ant/apache-ant-1.6.5	
#APACHE_HOME=/CP1/appl/home2/secp/software/apl/apache2	
#ORACLE_BASE=/CP1/oracp101/R817/app/oracle	
ORACLE_BASE=/PZ2/mdb1/orapz200/app/oracle	
#ORACLE_HOME=/CP1/oracp101/R817/app/oracle/product/8.1.7	
ORACLE_HOME=/PZ2/mdb1/orapz200/app/oracle/product/11.2.0	
#ORACLE_PATH=/CP1/oracp101/R817/app/oracle/product/8.1.7/bin:.	
ORACLE_PATH=/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/bin:.	
#ORACLE_SID=CP11	
ORACLE_SID=PZ21	
ORACLE_TERM=vt100	
#CLASSPATH=/CP1/appl/home2/secp/software/apl/j2sdk/j2sdk1.4.2_08/lib/tools.jar:/CP1/appl/home2/secp/software/apl/tomcat/jakarta-tomcat-5.0.28/lib/servlet.jar:/CP1/appl/home2/secp/software/apl/tomcat/jakarta-tomcat-5.0.28/lib/mail.jar:/CP1/oracp101/R817/app/oracle/product/8.1.7/JRE:/CP1/oracp101/R817/app/oracle/product/8.1.7/jlib	
CLASSPATH=/PZ2/mdb1/home/aplpz219/software/apl/jdk/jdk1.8.0_162/lib/tools.jar:/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/JRE:/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/jlib	
#ORA_NLS33=/CP1/oracp101/R817/app/oracle/product/8.1.7/ocommon/nls/admin/data	
ORA_NLS33=/PZ2/mdb1/orapz200/app/oracle/product/11.2.0/ocommon/nls/admin/data	
NLS_LANG=Japanese_Japan.JA16SJIS	
#EDISON_CONF=/CP1/appl/home2/secp/HEDISON/hedison/.edisonrc	
EDISON_CONF=/PZ2/mdb1/home/aplpz219/HEDISON/hedison/.edisonrc	
	
export HOME	
export PATH	
export LOGNAME	
export HZ	
export TERM	
export TZ	
export SHELL	
export MAIL	
export LANG	
export _DVFS_RECONFIG	
export PWD	
export USER	
export EDITOR	
export VISUAL	
export LD_LIBRARY_PATH	
export MANPATH	
export JAVA_HOME	
#export PERL_HOME	
#export TOM_HOME	
#export ANT_HOME	
#export APACHE_HOME	
export ORACLE_BASE	
export ORACLE_HOME	
export ORACLE_PATH	
export ORACLE_SID	
export ORACLE_TERM	
export CLASSPATH	
export ORA_NLS33	
export NLS_LANG	
export EDISON_CONF	
	
op_date=`date '+%Y%m%d%H%M'`	
log=$TOP/log/EIATA10100LG1.log.$op_date	
	
echo '*** Check data before submit' > $log	
	
sqlplus -s jsis00c6/grrs002 << ! >> $log	
set pagesize 50000	
select	
	PROCESS_FLG,
	APPL_FLG,
	count(*)
from	
	T_OUT_INSPECT_SUBSTA_REQ
group by	
	PROCESS_FLG,
	APPL_FLG
order by	
	PROCESS_FLG,
	APPL_FLG
;	
!	
	
echo '*** Start at' `date '+%Y/%m/%d %H:%M:%S'` >> $log	
$EDI/bin/EIATA10101LG1.sh	
$EDI/bin/EIATA10102LG1.sh	
$EDISON/Application/edisonA101.csh	
echo '*** Complete at' `date '+%Y/%m/%d %H:%M:%S'` >> $log	
	
echo ' ' >> $log	
echo '*** Check data after submit' >> $log	
	
sqlplus -s jsis00c6/grrs002 << ! >> $log	
set pagesize 50000	
select	
	PROCESS_FLG,
	APPL_FLG,
	count(*)
from	
	T_OUT_INSPECT_SUBSTA_REQ
group by	
	PROCESS_FLG,
	APPL_FLG
order by	
	PROCESS_FLG,
	APPL_FLG
;	
!	
exit 0	
