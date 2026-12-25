# Kurdish Data Collector

[English](README.md) · Kurmancî

Kurdish Data Collector platformeke li ser bingeha Djangoyê ye ji bo berhevkirin û pêvajokirina nivîsên Kurdî (Kurmancî) ji belgeyên PDFê yên barkirî. Nivîsên şandî têne derxistin, nirxandin û di danegeheke birêvebirî de têne hilanîn, paşê ji bo piştgiriya çavkaniyên vekirî yên zimanê Kurdî li datasetek Hugging Faceê têne weşandin.

---

## Taybetmendî
- Barkirina PDFê û derxistina nivîsê ya otomatîk (PyPDF2 + PDFMiner)
- Entegrasyona Supabase Storageê ji bo birêvebirina pelan
- Panela rêveberiyê ji bo nirxandin, pejirandin an redkirina şandiyan
- Nûkirinên otomatîk ên dataseta Hugging Faceê ji bo şandiyên pejirandî
- Rastandina rêveberiyê ya ewle

---

## Rêbernameya sazkirinê

### 1. Depoyê clone bike
```bash
git clone https://github.com/HappyHackingSpace/Kurdish-Dataset.git
cd Kurdish-Dataset/backend
```

### 2. Jîngeheke virtual çêke û çalak bike
```bash
python -m venv venv
# Windows
.\venv\Scripts\activate
# macOS/Linux
source venv/bin/activate
```

### 3. Girêdayiyan saz bike
```bash
pip install -r ../requirements.txt
```

### 4. Guhêrbarên jîngehê mîheng bike
`.env.example` kopî bike û navê wê bike `.env`, paşê agahiyên xwe yên têketinê tije bike:
```bash
cp ../.env.example ../.env
```

### 5. Migrationên danegehê bixebitîne
```bash
python manage.py migrate
```

### 6. Superuserekî çêke (ji bo gihîştina rêveberiyê)
```bash
python manage.py createsuperuser
```

### 7. Serverê pêşdebirinê bide destpêkirin
```bash
python manage.py runserver localhost:8000
```

Bigihîje sepanê li **http://localhost:8000**

---

## Guhêrbarên jîngehê
```text
DJANGO_DEBUG=1
SECRET_KEY=your-secret-key
DJANGO_ALLOWED_HOSTS=127.0.0.1,localhost
DJANGO_CSRF_TRUSTED=http://127.0.0.1:8000,http://localhost:8000

SUPABASE_URL=https://your-ref.supabase.co

SUPABASE_SERVICE_ROLE_KEY=your-service-role-key
SUPABASE_KEY=your-supabase-key
SUPABASE_BUCKET=your-bucket

HUGGINGFACE_TOKEN=your-huggingface-token
```

## Lîsans
Di bin Lîsansa MIT de ye. Ji bo hûrguliyan li pelê [LICENSE](LICENSE) binêre.
