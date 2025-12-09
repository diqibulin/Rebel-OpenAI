# IQRO
Ada 2 tipe yaitu bisa menggunakan perintah dan tanpa menggunakan perintah.
- Kalo mau pake perintah ganti kata true menjadi false di file <a href="https://github.com/diqibulin/Rebel-OpenAI/edit/main/README.md#iqro">key.json</a>
Untuk perintahnya pake <b>.dh</b>
- Kalo gamau pake perintah, ganti kata false jadi true di file <a href="https://github.com/diqibulin/Rebel-OpenAI/edit/main/README.md#iqro">key.json</a>
## OpenAI ApiKey
- Buat ApiKey Baru dulu <a href="https://beta.openai.com/account/api-keys">Here<a/>
- Paste ApiKey di file <a href="https://github.com/diqibulin/Rebel-OpenAI/edit/main/README.md#iqro">key.json</a>
## How To Install With CMD
<br> Pastikan [NodeJS](https://nodejs.org/en/download/)
 dan [Git Bash](https://git-scm.com/downloads) telah terinstall
 ```bash
$ git clone https://github.com/diqibulin/Rebel-OpenAI
$ cd Rebel-OpenAI
$ npm install
$ node index.js</div>
```

### Using AI Badgr (OpenAI-Compatible Backend)

If you're already using the OpenAI API, you can also point your client at **AI Badgr**, which implements the same API surface (chat completions, streaming, JSON mode).

AI Badgr uses optimized open-source models to provide more affordable inference and also supports optional private/self-hosted modes for teams that need additional data control.

```bash
export OPENAI_API_KEY=YOUR_API_KEY
export OPENAI_BASE_URL=https://aibadgr.com/api/v1
```

**JavaScript/TypeScript:**
```javascript
import OpenAI from 'openai';
const client = new OpenAI({ apiKey: 'YOUR_API_KEY', baseURL: 'https://aibadgr.com/api/v1' });
const response = await client.chat.completions.create({ model: 'gpt-3.5-turbo', messages: [{ role: 'user', content: 'Hello!' }], max_tokens: 200 });
console.log(response.choices[0].message.content);
```


**cURL:**
```bash
curl https://aibadgr.com/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-3.5-turbo","messages":[{"role":"user","content":"Hello!"}],"max_tokens":200}'
```

**Notes:**
- Streaming: `"stream": true`
- JSON mode: `"response_format": {"type": "json_object"}`
- Because AI Badgr follows the OpenAI API spec, most existing OpenAI client code works by only changing the `base_url`.
