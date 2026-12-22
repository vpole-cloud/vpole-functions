FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
WORKDIR /src
COPY . .
RUN dotnet publish samples/Pole.Functions.Sample/Pole.Functions.Sample.csproj -c Release -o /app

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS final
WORKDIR /app
COPY --from=build /app .
ENV ASPNETCORE_URLS=http://+:8080
EXPOSE 8080
# vPole runs Function containers with runAsNonRoot and a read-only root filesystem.
USER $APP_UID
ENTRYPOINT ["dotnet", "Pole.Functions.Sample.dll"]
