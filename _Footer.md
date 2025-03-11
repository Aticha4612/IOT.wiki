
 **blynk 5W75onc55EkMGwsfP1aKYUxjHb56n8C9**อาจจะเปลี่ยน
ip 10.119.109.146

influxdb
http://10.119.109.146:8086/onboarding/1
name: aticha
prw: 12345678
Org: dbis65
Buc: dbis

grafana
http://10.119.109.146:3000/login
name+prw: admin

แก้ในArduino บรรนทัด16 เก่า
#define INFLUXDB_URL "http://10.119.109.146:8086"
#define INFLUXDB_TOKEN "SEWVA3TalE3-E3SB06RumtGECB05Q2aEv6DnG43B5VmTV06eWfMZd4-z9ul5D9V36OmyQRAkd8CKr8Qmn7Bsbw=="
#define INFLUXDB_ORG "7d31d98ecdcd41c1"
#define INFLUXDB_BUCKET "dbis"

ใหม่
#define INFLUXDB_URL "http://10.119.109.146:8086"
#define INFLUXDB_TOKEN "By5rh0_15Tup2WXw8fDOKym-uczHeoCKpZ-inuHW5EbQjX-8TPxjk7KNRP0yvXieqd01hILztUq3MdtmSEk55Q=="
#define INFLUXDB_ORG "7d31d98ecdcd41c1"
#define INFLUXDB_BUCKET "dbis"
