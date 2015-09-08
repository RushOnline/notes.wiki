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

## Повтор запуска команды в контейнере

~~~bash
docker start -ai <TAB>
~~~

## Локальный реестр

~~~bash
docker run -d -p 5000:5000 --restart=always --name registry registry:2

docker tag centos:6 localhost:5000/centos:6
docker push localhost:5000/centos:6

docker pull localhost:5000/centos:6

~~~

### Список образов в локальном реестре

~~~bash
docker exec -it registry ls -- /var/lib/registry/docker/registry/v2/repositories/
~~~