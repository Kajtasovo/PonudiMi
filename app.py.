import os, sqlite3, secrets, uuid
from flask import Flask, request, session, redirect, render_template_string, abort, send_from_directory
from werkzeug.security import generate_password_hash, check_password_hash
app=Flask(__name__)
app.secret_key=os.environ.get('SECRET_KEY') or secrets.token_hex(32)
app.config['MAX_CONTENT_LENGTH']=6*1024*1024
ROOT=os.path.dirname(os.path.abspath(__file__)); UP=os.path.join(ROOT,'uploads'); os.makedirs(UP,exist_ok=True)
def db():
 c=sqlite3.connect(os.environ.get('DATABASE_PATH',os.path.join(ROOT,'ponudimi.db'))); c.row_factory=sqlite3.Row; c.execute('PRAGMA foreign_keys=ON'); return c
with db() as c:
 c.executescript('''CREATE TABLE IF NOT EXISTS users(id INTEGER PRIMARY KEY,email TEXT UNIQUE,name TEXT,password TEXT,role TEXT); CREATE TABLE IF NOT EXISTS wants(id INTEGER PRIMARY KEY,buyer INTEGER REFERENCES users(id),title TEXT,category TEXT,description TEXT,photo TEXT,accepted INTEGER); CREATE TABLE IF NOT EXISTS offers(id INTEGER PRIMARY KEY,want INTEGER REFERENCES wants(id),seller INTEGER REFERENCES users(id),price INTEGER,description TEXT,UNIQUE(want,seller)); CREATE TABLE IF NOT EXISTS messages(id INTEGER PRIMARY KEY,offer INTEGER REFERENCES offers(id),sender INTEGER REFERENCES users(id),body TEXT); CREATE TABLE IF NOT EXISTS reviews(id INTEGER PRIMARY KEY,offer INTEGER UNIQUE REFERENCES offers(id),rating INTEGER,body TEXT);''')
 if os.environ.get('ADMIN_EMAIL') and os.environ.get('ADMIN_PASSWORD'):
  c.execute('INSERT OR IGNORE INTO users(email,name,password,role) VALUES(?,?,?,?)',(os.environ['ADMIN_EMAIL'].lower(),'Administrator',generate_password_hash(os.environ['ADMIN_PASSWORD']),'admin'))
CATS=['Telefoni','Računari','Automobili','Kuća i bašta','Odeća','Ostalo']
BASE='''<!doctype html><html lang=sr><meta charset=utf-8><meta name=viewport content="width=device-width,initial-scale=1"><title>PonudiMi</title><style>*{box-sizing:border-box}body{margin:0;background:#f3f6fa;color:#182638;font:16px system-ui}header{background:white;padding:18px 5%;display:flex;gap:18px;align-items:center;flex-wrap:wrap}a{color:#1559ad;text-decoration:none;font-weight:700}main{max-width:960px;margin:auto;padding:20px}section{background:#163d73;color:white;padding:32px;border-radius:22px}h1{font-size:clamp(28px,5vw,48px);margin:0}article{background:white;border:1px solid #dce4ee;border-radius:16px;padding:20px;margin:15px 0}input,select,textarea,button{font:inherit;padding:12px;border:1px solid #ccd6e2;border-radius:9px;margin:6px 0;width:100%}button,.btn{background:#1559ad;color:white;border:0;padding:12px;border-radius:9px;cursor:pointer;display:inline-block}header form{margin:0}img{max-width:100%;max-height:250px;border-radius:10px}small{color:#586a80}p{overflow-wrap:anywhere;white-space:pre-wrap}</style><header><a href="/" style="font-size:26px">PonudiMi</a>{% if u %}<span>{{u.name}}</span>{% if u.role=='buyer' %}<a href="/new">Objavi zahtev</a>{% endif %}{% if u.role=='admin' %}<a href="/admin">Administracija</a>{% endif %}<form action="/logout" method=post><input type=hidden name=csrf value="{{csrf}}"><button>Odjava</button></form>{% else %}<a href="/login">Prijava</a><a href="/register">Registracija</a>{% endif %}</header><main>'''
END='</main></html>'
def user():
 with db() as c:return c.execute('SELECT * FROM users WHERE id=?',(session.get('uid'),)).fetchone()
@app.before_request
def guard():
 session.setdefault('csrf',secrets.token_hex(24))
 if request.method=='POST' and request.form.get('csrf')!=session['csrf']:abort(400)
def page(body,**kw):return render_template_string(BASE+body+END,u=user(),csrf=session['csrf'],cats=CATS,**kw)
TOKEN='<input type=hidden name=csrf value="{{csrf}}">'
def require(role=None):
 u=user()
 if not u or (role and u['role']!=role):abort(403)
 return u
@app.route('/')
def home():
 with db() as c:rows=c.execute('SELECT w.*,u.name,(SELECT COUNT(*) FROM offers WHERE want=w.id) n FROM wants w JOIN users u ON u.id=w.buyer WHERE w.title LIKE ? AND (?="" OR w.category=?) ORDER BY w.id DESC',('%'+request.args.get('q','')+'%',request.args.get('cat',''),request.args.get('cat',''))).fetchall()
 return page('''<section><h1>Ti tražiš. Prodavci nude.</h1><p>Objavi šta želiš da kupiš i izaberi najbolju ponudu.</p><a class=btn href="/new">Objavi zahtev</a></section><form><input name=q placeholder="Pretraži proizvode"><select name=cat><option value="">Sve kategorije</option>{% for x in cats %}<option>{{x}}</option>{% endfor %}</select><button>Pretraži</button></form>{% for w in rows %}<article><small>{{w.category}} · {{w.n}} ponuda · {{'Zatvoreno' if w.accepted else 'Otvoreno'}}</small><h2><a href="/want/{{w.id}}">{{w.title}}</a></h2>{% if w.photo %}<img src="/photo/{{w.photo}}">{% endif %}<p>{{w.description}}</p></article>{% else %}<article>Još nema zahteva.</article>{% endfor %}''',rows=rows)
@app.route('/register',methods=['GET','POST'])
@app.route('/login',methods=['GET','POST'])
def auth():
 reg=request.path=='/register'; error=''
 if request.method=='POST':
  f=request.form; email=f.get('email','').strip().lower(); pw=f.get('password','')
  with db() as c:
   if reg:
    try:
     if '@' not in email or len(pw)<8 or f.get('role') not in ('buyer','seller') or not f.get('name','').strip():raise ValueError()
     uid=c.execute('INSERT INTO users(email,name,password,role) VALUES(?,?,?,?)',(email,f['name'][:100],generate_password_hash(pw),f['role'])).lastrowid
    except (ValueError,sqlite3.IntegrityError):uid=None
   else:
    row=c.execute('SELECT * FROM users WHERE email=?',(email,)).fetchone();uid=row['id'] if row and check_password_hash(row['password'],pw) else None
   if uid:session.clear();session['uid']=uid;return redirect('/')
   error='Proveri podatke.'
 return page('<article><h2>{{"Registracija" if reg else "Prijava"}}</h2><p>{{error}}</p><form method=post>'+TOKEN+'''{% if reg %}<input name=name required placeholder="Ime"><select name=role><option value=buyer>Kupac</option><option value=seller>Prodavac</option></select>{% endif %}<input type=email name=email required placeholder="Email"><input type=password name=password required placeholder="Lozinka"><button>Nastavi</button></form></article>''',reg=reg,error=error)
@app.post('/logout')
def logout():session.clear();return redirect('/')
@app.route('/new',methods=['GET','POST'])
def new():
 if not user():return redirect('/login')
 u=require('buyer')
 if request.method=='POST':
  f=request.form; photo=None; file=request.files.get('photo')
  if not f.get('title','').strip() or f.get('category') not in CATS:abort(400)
  if file and file.filename:
   from PIL import Image
   try:
    im=Image.open(file.stream); im.thumbnail((1200,1200)); photo=uuid.uuid4().hex+'.jpg';im.convert('RGB').save(os.path.join(UP,photo))
   except Exception:abort(400)
  with db() as c:i=c.execute('INSERT INTO wants(buyer,title,category,description,photo) VALUES(?,?,?,?,?)',(u['id'],f['title'][:150],f['category'],f.get('description','')[:3000],photo)).lastrowid
  return redirect('/want/'+str(i))
 return page('<article><h2>Šta želiš da kupiš?</h2><form method=post enctype=multipart/form-data>'+TOKEN+'<input name=title required placeholder="Naziv proizvoda"><select name=category>{% for x in cats %}<option>{{x}}</option>{% endfor %}</select><textarea name=description placeholder="Opis i željeno stanje"></textarea><input type=file name=photo accept="image/*"><button>Objavi</button></form></article>')
@app.get('/photo/<name>')
def photo(name):return send_from_directory(UP,name)
@app.route('/want/<int:i>',methods=['GET','POST'])
def want(i):
 u=user()
 with db() as c:
  w=c.execute('SELECT * FROM wants WHERE id=?',(i,)).fetchone()
  if not w:abort(404)
  if request.method=='POST':
   require('seller')
   try:price=int(request.form['price']);assert 0<price<=100000000
   except (ValueError,AssertionError):abort(400)
   if w['accepted']:abort(400)
   c.execute('INSERT INTO offers(want,seller,price,description) VALUES(?,?,?,?) ON CONFLICT(want,seller) DO UPDATE SET price=excluded.price,description=excluded.description',(i,u['id'],price,request.form.get('description','')[:2000]));return redirect(request.path)
  offers=c.execute('SELECT o.*,u.name,(SELECT AVG(r.rating) FROM reviews r JOIN offers oo ON oo.id=r.offer WHERE oo.seller=o.seller) rating FROM offers o JOIN users u ON u.id=o.seller WHERE want=? ORDER BY price',(i,)).fetchall()
 return page('''<article><h1>{{w.title}}</h1><p>{{w.description}}</p>{% if w.photo %}<img src="/photo/{{w.photo}}">{% endif %}</article>{% if u and u.role=='seller' and not w.accepted %}<article><h2>Pošalji ili izmeni ponudu</h2><form method=post>'''+TOKEN+'''<input type=number min=1 name=price required placeholder="Cena u RSD"><textarea name=description placeholder="Uslovi ponude"></textarea><button>Pošalji</button></form></article>{% endif %}<h2>Ponude</h2>{% for o in offers %}<article><h2>{{o.price}} RSD</h2><p>{{o.name}} · Ocena: {{'%.1f'|format(o.rating) if o.rating else 'Nema ocena'}}</p><p>{{o.description}}</p>{% if w.accepted==o.id %}<strong>Prihvaćena ponuda</strong>{% endif %}{% if u and u.id==w.buyer and not w.accepted %}<form method=post action="/accept/{{o.id}}">'''+TOKEN+'''<button>Prihvati ponudu</button></form>{% endif %}{% if u and (u.id==w.buyer or u.id==o.seller) %}<a href="/chat/{{o.id}}">Poruke i ocena</a>{% endif %}</article>{% endfor %}''',w=w,offers=offers)
@app.post('/accept/<int:i>')
def accept(i):
 u=require('buyer')
 with db() as c:
  o=c.execute('SELECT * FROM offers WHERE id=?',(i,)).fetchone()
  if not o:abort(404)
  if not c.execute('UPDATE wants SET accepted=? WHERE id=? AND buyer=? AND accepted IS NULL',(i,o['want'],u['id'])).rowcount:abort(403)
 return redirect('/want/'+str(o['want']))
@app.route('/chat/<int:i>',methods=['GET','POST'])
def chat(i):
 u=require()
 with db() as c:
  o=c.execute('SELECT o.*,w.buyer,w.accepted FROM offers o JOIN wants w ON w.id=o.want WHERE o.id=?',(i,)).fetchone()
  if not o or u['id'] not in (o['buyer'],o['seller']):abort(403)
  if request.method=='POST':
   if 'rating' in request.form:
    if u['id']!=o['buyer'] or o['accepted']!=i or request.form['rating'] not in ['1','2','3','4','5']:abort(403)
    c.execute('INSERT INTO reviews(offer,rating,body) VALUES(?,?,?) ON CONFLICT(offer) DO UPDATE SET rating=excluded.rating,body=excluded.body',(i,int(request.form['rating']),request.form.get('body','')[:1000]))
   elif request.form.get('body','').strip():c.execute('INSERT INTO messages(offer,sender,body) VALUES(?,?,?)',(i,u['id'],request.form['body'][:2000]))
   return redirect(request.path)
  rows=c.execute('SELECT m.*,u.name FROM messages m JOIN users u ON u.id=m.sender WHERE offer=? ORDER BY m.id',(i,)).fetchall()
 return page('<article><h2>Privatne poruke</h2>{% for m in rows %}<p><b>{{m.name}}</b>: {{m.body}}</p>{% endfor %}<form method=post>'+TOKEN+'<textarea name=body required></textarea><button>Pošalji</button></form></article>{% if u.id==o.buyer and o.accepted==o.id %}<article><h2>Oceni prodavca</h2><form method=post>'+TOKEN+'<select name=rating>{% for n in range(1,6) %}<option>{{n}}</option>{% endfor %}</select><textarea name=body></textarea><button>Sačuvaj ocenu</button></form></article>{% endif %}',rows=rows,o=o)
@app.route('/admin',methods=['GET','POST'])
def admin():
 require('admin')
 with db() as c:
  if request.method=='POST':
   i=int(request.form['id']);c.execute('DELETE FROM reviews WHERE offer IN (SELECT id FROM offers WHERE want=?)',(i,));c.execute('DELETE FROM messages WHERE offer IN (SELECT id FROM offers WHERE want=?)',(i,));c.execute('DELETE FROM offers WHERE want=?',(i,));c.execute('DELETE FROM wants WHERE id=?',(i,));return redirect('/admin')
  rows=c.execute('SELECT * FROM wants').fetchall();users=c.execute('SELECT id,name,email,role FROM users').fetchall()
 return page('<h2>Administracija</h2><article><h3>Korisnici</h3>{% for x in users %}<p>{{x.name}} · {{x.email}} · {{x.role}}</p>{% endfor %}</article>{% for w in rows %}<article>{{w.title}}<form method=post>'+TOKEN+'<input type=hidden name=id value="{{w.id}}"><button>Obriši zahtev i ponude</button></form></article>{% endfor %}',rows=rows,users=users)
if __name__=='__main__':app.run(host='0.0.0.0',port=int(os.environ.get('PORT',8000)))
