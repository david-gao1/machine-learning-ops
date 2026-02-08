install:
	pip install --upgrade pip &&\
		pip install -r requirements.txt

format:
	black src/*.py

lint:
	pylint --disable=R,C src/*.py

test:
	python -m pytest -vv tests/*.py

train:
	python src/train.py

all: install lint test format
