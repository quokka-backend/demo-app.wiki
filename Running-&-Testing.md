### Running

docker build -t (image-tagname) .
docker run -dp 3000:3000 (image-tagname)

### Testing

http://(IP):3000/api/v1/test
should give the output {"success":true}