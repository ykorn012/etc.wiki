Welcome to the etc wiki!
http://bcho.tistory.com/1119

http://hamait.tistory.com/439
플룸의 메인 목적은 하둡으로 데이터를 공급해주는것이다. 이것은 하둡의 모니터링시스템/파일시스템/파일 포맷/Morphlines 같은 유틸리티들 과 밀접하게 통합되어져있다. 많은 플룸 개발자들의 노력으로  하둡과 호환성을 유지하도록 하고있다. 물론 플룸의 소스디자인/싱크/채널들은 데이터를 다른 시스템과 유연하게 이동하는데 사용하게 할수도 있게한다. 그러나 주요기술은 하둡과의 인터그레이션이다

카프카의 메인 목적은 분산 pub-sub 메세징 시스템이다. 많은 개발자의 노력으로 구독자들이 정확히 그들이 흥미있어하는 메세지를 읽을수있도록 해주고있다. 그리고 그것의 분산시스템은 확장가능하며 신뢰성있게 해주고있다. 이것은 특별히 하둡에게 데이터를 공급해주기위해서 만들어진것은 아니다. 

요약:
만약 당신이 로그파일 같은 비관계적데이터소스를 가지고있다면 플룸을 사용하라.
만약 당신이 하둡같은  다양한 시스템과 연결되어  높은 신뢰성/확장성있는 엔터프라이즈 메세징 시스템이 필요하다면 카프카를 사용하라.

Kafka http://epicdevs.com/17
http://readme.skplanet.com/wp-content/uploads/3-3-서정욱_SK-주식회사-CC_실시간-분산병렬-CEP-플랫폼-구축사례.pdf

https://libraries.io/github/wosyingjun/Leek
https://www.slideshare.net/tedwon/real-time-bigdataanalyticspracticewithunstructureddata
http://blog.cloudera.com/blog/2014/11/flafka-apache-flume-meets-apache-kafka-for-event-processing/
http://www.zdnet.co.kr/news/news_view.asp?artice_id=20170118155937 Apache Beam
http://gyrfalcon.tistory.com/entry/Flink-1-%EC%86%8C%EA%B0%9C-Basic-Concept apache flink
http://gyrfalcon.tistory.com/entry/Flink-1-소개-Basic-Concept
https://industrialiot.co.kr/iiotplatform/?q=YToxOntzOjEyOiJrZXl3b3JkX3R5cGUiO3M6MzoiYWxsIjt9&bmode=view&idx=43074&t=board
https://www.gta.ufrj.br/ftp/gta/TechReports/ALD16b.pdf
https://margaretsoftware.files.wordpress.com/2014/12/ecb0a8ec84b8eb8c80-ec8ba4ec8b9ceab084-ebb985eb8db0ec9db4ed84b0-ebb684ec82b0-ec8b9cec8aa4ed859c-eb8f99ed96a5-ec8aa4ed8c8ced81acec9980.pdf