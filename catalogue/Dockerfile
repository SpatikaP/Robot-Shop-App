# Use a lightweight Node runtime for the catalogue service.
FROM node:18-alpine

# Enable Instana auto-profiling for runtime observability.
ENV INSTANA_AUTO_PROFILE true

# Expose the application port used by the service.
EXPOSE 8080

# Set the working directory inside the container.
WORKDIR /opt/server

# Copy dependency manifest first so Docker can cache npm installs.
COPY package.json /opt/server/

# Install curl for Docker healthchecks and Node dependencies.
RUN apk add --no-cache curl && npm install

# Copy the application entrypoint after dependencies are installed.
COPY server.js /opt/server/

# Start the catalogue service.
CMD ["node", "server.js"]

