USER_UID := $(shell id -u)
USER_GID := $(shell id -g)

build:
	docker build \
	--build-arg USER_UID=$(USER_UID) \
	--build-arg USER_GID=$(USER_GID) \
	-f Dockerfile . -t ov --rm

run:
	docker run -itd --rm --net=host --pid host --ipc host --gpus all \
    --env=\"NVIDIA_DRIVER_CAPABILITIES=all\" --env="DISPLAY" \
    --env="QT_X11_NO_MITSHM=1" --volume="/tmp/.X11-unix:/tmp/.X11-unix:rw" \
	-v /dev:/dev \
	-v ./../../../:/home/workspace/ \
	--name ov ov

start:
	docker start ov

stop:
	docker stop ov

kill:
	docker kill ov

attach:
	docker exec -it ov bash

commit:
	docker commit ov ov2
	docker kill ov
	docker tag ov2 ov
