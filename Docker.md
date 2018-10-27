# Base image
Specifies the Docker image to create new layer from.

# Pushing images
Please use the built in terminal to tag and push images to the desired image repository.

### Pushing to GCP

Checkout this [guide](https://cloud.google.com/container-registry/docs/pushing-and-pulling) from Google to learn how to tag images for GCP.

# Build strategy

This section displays the docker file of each build strategy.

## Fast
Docker image is built by moving the current sources to image.

	FROM ## IMAGE NAME ##
	ENV WEBAPP /go/src/server
	RUN mkdir -p ${WEBAPP}
	COPY . ${WEBAPP}
	ENV PORT=## PORT NUMBER ## 
	WORKDIR ${WEBAPP}
	RUN go install
	RUN rm -rf ${WEBAPP} 
	EXPOSE ## PORT NUMBER ## 
	CMD server

## Small
Final Docker image will be built from `scratch`.

	FROM ## IMAGE NAME ## as builder
	ENV WEBAPP /go/src/server
	RUN mkdir -p ${WEBAPP}
	COPY . ${WEBAPP}
	ENV PORT=## PORT NUMBER ## 
	WORKDIR ${WEBAPP}
	RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o server .
	
	# start from scratch
	FROM scratch
	# Copy our static executable
	COPY --from=builder /go/src/server/server /server
	
	
	EXPOSE ## PORT NUMBER ##
	CMD ["/server"]

