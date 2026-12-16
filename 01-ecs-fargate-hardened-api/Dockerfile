# Stage 1: Build stage
FROM mcr.microsoft.com/dotnet/sdk:10.0-alpine AS build
WORKDIR /src

COPY ["SecureOrderApi.csproj", "./"]
RUN dotnet restore "SecureOrderApi.csproj"

COPY . .
RUN dotnet publish "SecureOrderApi.csproj" -c Release -o /app/publish /p:UseAppHost=false

# Stage 2: Minimal hardened runtime stage
FROM mcr.microsoft.com/dotnet/aspnet:10.0-alpine AS runtime
WORKDIR /app

# Create non-root system user and group
RUN addgroup -S appgroup && adduser -S appuser -G appgroup

# Copy published output with restrictive ownership
COPY --from=build --chown=appuser:appgroup /app/publish .

# Drop root privileges and bind to non-privileged port
USER appuser
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=10s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1

ENTRYPOINT ["dotnet", "SecureOrderApi.dll"]