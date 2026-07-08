# Build the dispatch service from a Go image that satisfies the current dependency requirements.
FROM golang:1.23-alpine AS build

# Set the working directory inside the build container.
WORKDIR /go/src/app

# Copy the Go source into the build container.
COPY main.go ./

# Initialize the module and resolve the required dependencies.
RUN go mod init dispatch && go get github.com/instana/go-sensor@v1.73.4 github.com/opentracing/opentracing-go@v1.2.0 github.com/streadway/amqp@v1.1.0 && go mod tidy

# Copy any remaining source files and build the binary.
COPY . .
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build -o /bin/dispatch .

# Use a minimal runtime image for the final container.
FROM alpine:latest

# Copy the compiled binary into the runtime image.
COPY --from=build /bin/dispatch /bin/dispatch

# Start the dispatch service.
CMD ["/bin/dispatch"]