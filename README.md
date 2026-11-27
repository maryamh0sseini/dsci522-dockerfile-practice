# DSCI 522 Dockerfile Practice

This repository demonstrates how to create a Docker
image using uv and publish it to Docker Hub with
GitHub Actions.

## Dependencies

- Python 3.14
- cowsay 6.1
- numpy 2.5.5

## Build the Docker image

docker build --tag dsci522-test .

## Test the image

docker run --rm dsci522-test uv run python -c \
"import cowsay, numpy; cowsay.cow(f'numpy says 1 + 2 + 3 = {numpy.sum([1, 2, 3])}')"
