# SHADOWSEC LICENSE (Vercel)
1. Buat DB Turso (turso.tech atau Vercel Marketplace > Storage > Turso) -> ambil URL & Auth Token.
2. Push folder ini ke GitHub -> Import di Vercel.
3. Isi Environment Variables (lihat .env.example): TURSO_DATABASE_URL, TURSO_AUTH_TOKEN, ADMIN_USER, ADMIN_PASS, TOKEN_SECRET.
4. Deploy. Buka https://domain-kamu.vercel.app -> login admin -> copy API key.
5. Di csharp/ShadowAuth.cs isi ApiUrl = https://domain-kamu.vercel.app/api/v1/auth
