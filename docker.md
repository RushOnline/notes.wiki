## Поиск образа

~~~bash
$ docker search centos
NAME                                        DESCRIPTION                                     STARS     OFFICIAL   AUTOMATED
centos                                      The official build of CentOS.                   1305      [OK]       
pdericson/centos                            Docker image for CentOS                         0                    [OK]
~~~

## Получение образа

~~~bash
REPOSITORY="centos"
TAG="6"
docker pull $REPOSITORY:$TAG
~~~

## Запуск временного контейнера

Все изменения в файловой системе, произошедшие во время выполнения, будут автоматически отменены по окончанию работы указанной программы.

~~~bash
CMD="/bin/bash"
REPOSITORY="centos"
TAG="6"
docker run --rm -i -t $REPOSITORY:$TAG $CMD
~~~