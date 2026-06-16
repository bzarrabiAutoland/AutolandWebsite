# Autoland Website

A modern, responsive marketing site for **Autoland** — the concierge car buying service for credit union members. Built with **C# / ASP.NET Core MVC** (.NET 10) and designed for hosting on **Azure App Service**.

## Features

- Modern, clean UI with Autoland brand colors (blue → teal gradient)
- Interactive vehicle search card (Buy / Sell-Trade tabs)
- "How it works", Services, and Credit Union member sections
- Smooth scroll-reveal animations, sticky blurred header, mobile nav
- Custom SVG logo (full lockup + icon mark)
- Accessible (reduced-motion support, semantic markup)

## Getting started

```bash
dotnet restore
dotnet run
```

Then open the URL shown in the console (default: http://localhost:5021).

## Project structure

- `Controllers/` — MVC controllers
- `Views/` — Razor views and shared layout
- `wwwroot/css/site.css` — design system and page styles
- `wwwroot/js/site.js` — scroll reveal, header, nav, search tabs
- `wwwroot/img/` — SVG logo assets

## Notes

- Client-side libraries under `wwwroot/lib/` (Bootstrap, jQuery) are restored automatically and are not committed.
- Update `Views/Home/Privacy.cshtml` with the final privacy policy before launch.
