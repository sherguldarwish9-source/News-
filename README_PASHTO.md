# د ټولنیزې شبکې Backend

دا پروژه د Facebook په څېر د ټولنیزې شبکې لومړنی Backend دی. ټکنالوژي:
- Python او FastAPI
- SQLite ډیټابېس
- SQLAlchemy
- JWT Login

## ۱. د Python نصب
په کمپیوټر کې Python 3.10 یا نوې نسخه نصب کړئ.

## ۲. د پروژې فولډر خلاص کړئ
Terminal یا CMD د همدې فولډر دننه خلاص کړئ.

## ۳. کتابتونونه نصب کړئ
```bash
python -m venv venv
```
Windows:
```bash
venv\Scripts\activate
```
Linux / macOS:
```bash
source venv/bin/activate
```
بیا:
```bash
pip install -r requirements.txt
```

## ۴. سرور چالان کړئ
```bash
uvicorn main:app --reload
```

## ۵. API په براوزر کې وګورئ
- API: http://127.0.0.1:8000
- د API ازمایښت او اسناد: http://127.0.0.1:8000/docs

## مهمې برخې
- `POST /auth/register` د نوي کارن ثبتول
- `POST /auth/login` ننوتل او Token اخیستل
- `GET /users/me` د خپل پروفایل معلومات
- `POST /posts` پوسټ جوړول
- `GET /posts` ټول پوسټونه
- `GET /posts/{post_id}` یو پوسټ
- `DELETE /posts/{post_id}` خپل پوسټ حذف کول
- `POST /posts/{post_id}/comments` تبصره لیکل
- `GET /posts/{post_id}/comments` تبصرې کتل
- `POST /posts/{post_id}/like` لایک کول
- `DELETE /posts/{post_id}/like` لایک لرې کول
- `GET /posts/{post_id}/likes` د لایک کوونکو نومونه

## د ثبتولو بېلګه
په `/docs` کې `POST /auth/register` ته دا JSON واستوئ:
```json
{
  "username": "omer",
  "email": "omer@example.com",
  "password": "StrongPass123"
}
```

## Login
`POST /auth/login` د form په بڼه غواړي:
- username: omer
- password: StrongPass123

له Login وروسته ترلاسه شوی `access_token` د `/docs` په سر کې د **Authorize** تڼۍ له لارې دننه کړئ. بیا خوندي Endpoints کارولای شئ.

## یادونې
- SQLite فایل `social_network.db` د لومړي ځل چالانېدو پر مهال په خپله جوړېږي.
- د خپرولو/Production لپاره `SECRET_KEY` حتماً بدل کړئ.
- د CORS `allow_origins=["*"]` په Production کې د خپل Frontend له اصلي ادرس سره محدود کړئ.
- دا لومړنۍ نسخه ده؛ د انځورونو پورته کول، پاسورډ بدلول، د پروفایل عکس، خبرتیاوې او د حساب تایید پکې لا نه دي شامل.
