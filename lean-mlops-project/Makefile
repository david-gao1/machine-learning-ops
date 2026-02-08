install:
	pip3 install --upgrade pip &&\
		pip3 install -r requirements.txt

format:
	black src/*.py

lint:
	pylint --disable=R,C src/*.py

test:
	python3 -m pytest -vv tests/*.py

train:
	python3 src/train.py

all: install lint test format
