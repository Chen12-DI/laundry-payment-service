# Menggunakan SDK .NET 8 untuk melakukan restore dan build project
FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src

# Copy seluruh file project ke dalam Docker image
COPY . .

# Melakukan restore package/library NuGet yang diperlukan
RUN dotnet restore

# Compile dan publish aplikasi ke dalam folder /app dalam mode Release
RUN dotnet publish -c Release -o /app

# Menggunakan runtime ASP.NET Core .NET 8 yang lebih ringan untuk menjalankan aplikasi
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY --from=build /app .

# Mengunci port internal agar berjalan di port 5029 (Sesuai port Microservice Payment kamu)
ENV ASPNETCORE_URLS=http://+:5029
EXPOSE 5029

# Eksekusi file utama Payment Service.
# PENTING: Ganti "PaymentService.dll" dengan nama file .dll asli hasil build Payment kamu jika berbeda!
ENTRYPOINT ["dotnet", "PaymentService.dll"]