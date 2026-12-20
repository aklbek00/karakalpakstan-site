
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Каракалпакстан — земля истории и легенд</title>
<meta name="description" content="Большой информационный сайт о Республике Каракалпакстан: история, культура, города, природа и Аральское море.">

<style>
:root {
  --dark: #071e24;
  --dark2: #0c3038;
  --teal: #12616a;
  --gold: #e9bd66;
  --cream: #f5f0e5;
  --white: #ffffff;
  --muted: #b8c9c8;
}
* { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  font-family: Arial, sans-serif;
  background: var(--cream);
  color: #17292c;
  line-height: 1.7;
}
a { color: inherit; text-decoration: none; }
button { cursor: pointer; font: inherit; }

header {
  background: rgba(7,30,36,.97);
  color: white;
  position: sticky;
  top: 0;
  z-index: 100;
  box-shadow: 0 4px 20px #0003;
}
.nav {
  max-width: 1250px;
  margin: auto;
  padding: 14px 22px;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
}
.logo {
  font-size: 21px;
  font-weight: 900;
  color: var(--gold);
  letter-spacing: 1px;
}
nav { display: flex; gap: 18px; flex-wrap: wrap; }
nav a { font-size: 13px; color: #e8eeee; }
nav a:hover { color: var(--gold); }

.hero {
  min-height: 650px;
  color: white;
  display: flex;
  align-items: center;
  background:
    linear-gradient(90deg,rgba(4,22,28,.9),rgba(4,22,28,.35)),
    url("https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=2000&q=85") center/cover;
}
.hero-content {
  max-width: 1250px;
  width: 100%;
  margin: auto;
  padding: 90px 25px;
}
.eyebrow {
  color: var(--gold);
  letter-spacing: 4px;
  font-size: 13px;
  font-weight: bold;
}
.hero h1 {
  font-size: clamp(42px,7vw,82px);
  line-height: 1.08;
  max-width: 850px;
  margin: 20px 0;
}
.hero p { max-width: 650px; color: #e0e8e7; font-size: 18px; }
.btn {
  display: inline-block;
  background: var(--gold);
  color: #17292c;
  padding: 13px 24px;
  border-radius: 5px;
  font-weight: bold;
  margin-top: 25px;
  border: 0;
}
.btn:hover { background: white; transform: translateY(-2px); }

.stats {
  max-width: 1100px;
  margin: -45px auto 50px;
  position: relative;
  display: grid;
  grid-template-columns: repeat(4,1fr);
  background: white;
  border-radius: 12px;
  box-shadow: 0 12px 35px #0002;
  padding: 25px;
}
.stat { text-align: center; padding: 12px; }
.stat strong { display: block; color: var(--teal); font-size: 30px; }
.stat span { color: #647477; font-size: 13px; }

section { padding: 75px 22px; }
.container { max-width: 1150px; margin: auto; }
.section-label {
  color: #a47b32;
  text-transform: uppercase;
  font-weight: bold;
  letter-spacing: 3px;
  font-size: 12px;
}
.section-title {
  font-size: clamp(30px,4vw,46px);
  color: var(--dark);
  line-height: 1.2;
  margin: 10px 0 20px;
}
.section-intro { max-width: 780px; color: #647477; margin-bottom: 35px; }

.two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 40px;
  align-items: center;
}
.photo {
  width: 100%;
  height: 340px;
  object-fit: cover;
  border-radius: 12px;
}
.feature-list { list-style: none; margin-top: 20px; }
.feature-list li { padding: 9px 0; border-bottom: 1px solid #ddd; }
.feature-list li::before { content: "✦ "; color: #b68a3b; }

.dark-section { background: var(--dark); color: white; }
.dark-section .section-title { color: white; }
.dark-section .section-intro { color: #bdcece; }

.cards {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 23px;
}
.card {
  background: white;
  border-radius: 12px;
  overflow: hidden;
  box-shadow: 0 8px 25px #00000010;
  transition: .25s;
}
.card:hover { transform: translateY(-7px); }
.card img { width: 100%; height: 220px; object-fit: cover; display: block; }
.card-body { padding: 22px; }
.card h3 { color: var(--dark); font-size: 21px; margin-bottom: 9px; }
.card p { color: #667679; font-size: 14px; }
.card-tag {
  display: inline-block;
  color: #906b2c;
  background: #f8efd9;
  padding: 4px 10px;
  border-radius: 20px;
  font-size: 11px;
  margin-bottom: 10px;
}

.timeline { border-left: 3px solid var(--gold); margin: 35px 0 0 10px; }
.timeline-item { padding: 0 0 30px 28px; position: relative; }
.timeline-item::before {
  content: "";
  width: 13px; height: 13px;
  background: var(--gold);
  border-radius: 50%;
  position: absolute; left: -8px; top: 8px;
}
.timeline-item h3 { color: var(--gold); margin-bottom: 5px; }
.timeline-item p { color: #c3d1d0; }

.fact-grid {
  display: grid;
  grid-template-columns: repeat(2,1fr);
  gap: 18px;
}
.fact {
  padding: 25px;
  border: 1px solid #ffffff25;
  border-radius: 10px;
  background: #ffffff08;
}
.fact strong { display: block; color: var(--gold); font-size: 22px; margin-bottom: 7px; }

.gallery {
  display: grid;
  grid-template-columns: repeat(3,1fr);
  gap: 12px;
}
.gallery img {
  width: 100%;
  height: 230px;
  object-fit: cover;
  border-radius: 8px;
  transition: .3s;
}
.gallery img:hover { transform: scale(1.025); }

.food-card {
  background: white;
  padding: 25px;
  border-radius: 10px;
  border-left: 4px solid var(--gold);
}
.food-card h3 { margin-bottom: 8px; color: var(--dark); }

.search-box {
  max-width: 500px;
  margin: 20px 0 30px;
  display: flex;
  gap: 8px;
}
.search-box input {
  width: 100%;
  padding: 13px;
  border: 1px solid #ccd5d4;
  border-radius: 6px;
  font-size: 15px;
}
.quiz {
  background: white;
  max-width: 700px;
  padding: 30px;
  border-radius: 12px;
  color: var(--dark);
}
.quiz button {
  display: block;
  width: 100%;
  text-align: left;
  padding: 12px 15px;
  margin-top: 10px;
  border: 1px solid #d5dddd;
  border-radius: 6px;
  background: #f8faf9;
}
.quiz button:hover { background: #f7edda; }
#quiz-result { margin-top: 15px; font-weight: bold; }

footer {
  background: #04171c;
  color: #c4d1d0;
  padding: 50px 22px;
  text-align: center;
}
footer h2 { color: var(--gold); margin-bottom: 12px; }
.footer-links { display: flex; justify-content: center; gap: 20px; flex-wrap: wrap; margin: 20px; }
.footer-links a:hover { color: var(--gold); }
.top-button {
  position: fixed;
  right: 20px;
  bottom: 20px;
  background: var(--gold);
  color: var(--dark);
  border: 0;
  width: 45px;
  height: 45px;
  border-radius: 50%;
  font-size: 20px;
  z-index: 50;
}

@media(max-width:800px) {
  .nav { flex-direction: column; }
  nav { justify-content: center; gap: 10px; }
  .stats { margin: 20px; grid-template-columns: repeat(2,1fr); }
  .two-col { grid-template-columns: 1fr; }
  .cards { grid-template-columns: repeat(2,1fr); }
  .fact-grid { grid-template-columns: 1fr; }
}
@media(max-width:550px) {
  .cards,.gallery { grid-template-columns: 1fr; }
  .hero { min-height: 560px; }
  .hero p { font-size: 16px; }
  section { padding: 55px 17px; }
}
</style>
</head>

<body>

<header>
  <div class="nav">
    <a class="logo" href="#home">QARAQALPAQSTAN</a>
    <nav>
      <a href="#about">О регионе</a>
      <a href="#history">История</a>
      <a href="#places">Места</a>
      <a href="#aral">Арал</a>
      <a href="#culture">Культура</a>
      <a href="#food">Кухня</a>
      <a href="#gallery">Галерея</a>
      <a href="#quiz">Тест</a>
    </nav>
  </div>
</header>

<main>
<section class="hero" id="home">
  <div class="hero-content">
    <div class="eyebrow">РЕСПУБЛИКА УЗБЕКИСТАН</div>
    <h1>Каракалпакстан — земля истории и легенд</h1>
    <p>
      Откройте удивительный край древних цивилизаций,
      бескрайних пустынь, великой истории, самобытной культуры
      и неповторимой природы.
    </p>
    <a href="#about" class="btn">Исследовать регион →</a>
  </div>
</section>

<div class="stats">
  <div class="stat"><strong>166,6 тыс.</strong><span>км² — площадь</span></div>
  <div class="stat"><strong>Нукус</strong><span>столица республики</span></div>
  <div class="stat"><strong>Амударья</strong><span>главная река региона</span></div>
  <div class="stat"><strong>Арал</strong><span>знаменитое море региона</span></div>
</div>

<section id="about">
<div class="container">
  <div class="two-col">
    <div>
      <div class="section-label">Знакомство с регионом</div>
      <h2 class="section-title">Край с уникальным характером</h2>
      <p>
        Республика Каракалпакстан расположена на северо-западе
        Узбекистана. Это крупнейшая по площади административная
        территория страны. Её земли охватывают часть пустыни
        Кызылкум, плато Устюрт, дельту Амударьи и территорию
        вокруг Аральского моря.
      </p>
      <p>
        Каракалпакстан известен древними памятниками, богатым
        культурным наследием, традиционным искусством и
        гостеприимством жителей. Здесь прошлое и современность
        соединяются в особую историю.
      </p>
      <ul class="feature-list">
        <li>Столица — город Нукус.</li>
        <li>Официальное название — Республика Каракалпакстан.</li>
        <li>Регион находится в составе Республики Узбекистан.</li>
        <li>Крупные природные территории — Устюрт и Кызылкум.</li>
      </ul>
    </div>
    <img class="photo" src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=1000&q=85" alt="Природный пейзаж">
  </div>
</div>
</section>

<section class="dark-section" id="history">
<div class="container">
  <div class="section-label">Сквозь века</div>
  <h2 class="section-title">История Каракалпакстана</h2>
  <p class="section-intro">
    Территория современного Каракалпакстана была частью
    исторических путей и культурных контактов Центральной Азии.
    Здесь сохранились следы древних поселений и крепостей.
  </p>
  <div class="timeline">
    <div class="timeline-item">
      <h3>Древние эпохи</h3>
      <p>В регионе развивались поселения, земледелие и торговые связи.
      Археологические памятники свидетельствуют о долгой истории
      человеческой жизни в низовьях Амударьи.</p>
    </div>
    <div class="timeline-item">
      <h3>Древний Хорезм</h3>
      <p>Оазисы и крепости Хорезма были важными центрами культуры,
      хозяйства и обороны. До наших дней дошли впечатляющие
      археологические комплексы.</p>
    </div>
    <div class="timeline-item">
      <h3>Средние века</h3>
      <p>Регион продолжал развиваться благодаря торговле,
      ремёслам, земледелию и культурному обмену между народами.</p>
    </div>
    <div class="timeline-item">
      <h3>Новая история</h3>
      <p>В разные периоды территория входила в состав различных
      государственных образований Центральной Азии. Менялись
      административные границы и политические условия.</p>
    </div>
    <div class="timeline-item">
      <h3>Современный Каракалпакстан</h3>
      <p>Сегодня Каракалпакстан является республикой в составе
      Узбекистана. Нукус — административный, образовательный
      и культурный центр региона.</p>
    </div>
  </div>
</div>
</section>

<section id="places">
<div class="container">
  <div class="section-label">Путешествия и открытия</div>
  <h2 class="section-title">Знаменитые места</h2>
  <p class="section-intro">
    Каракалпакстан хранит удивительные памятники истории,
    архитектуры и археологии.
  </p>

  <div class="search-box">
    <input id="place-search" type="text" placeholder="Найти место на странице...">
  </div>

  <div class="cards" id="place-cards">
    <article class="card">
      <img src="https://images.unsplash.com/photo-1533158326339-7f3cf2404354?auto=format&fit=crop&w=900&q=85" alt="Древняя крепость">
      <div class="card-body">
        <span class="card-tag">Археология</span>
        <h3>Аяз-Кала</h3>
        <p>Комплекс древних крепостей в Каракалпакстане.
        Он расположен среди пустынных ландшафтов и связан
        с историей древнего Хорезма.</p>
      </div>
    </article>

    <article class="card">
      <img src="https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format&fit=crop&w=900&q=85" alt="Архитектура">
      <div class="card-body">
        <span class="card-tag">Исторический памятник</span>
        <h3>Миздахкан</h3>
        <p>Большой историко-археологический комплекс
        недалеко от Ходжейли. Место известно древними
        сооружениями и легендами.</p>
      </div>
    </article>

    <article class="card">
      <img src="https://images.unsplash.com/photo-1561214115-f2f134cc4912?auto=format&fit=crop&w=900&q=85" alt="Музей">
      <div class="card-body">
        <span class="card-tag">Искусство</span>
        <h3>Музей Савицкого</h3>
        <p>Государственный музей искусств имени И. В. Савицкого
        в Нукусе известен коллекцией произведений искусства
        и предметов культурного наследия.</p>
      </div>
    </article>

    <article class="card">
      <img src="https://images.unsplash.com/photo-1500534623283-312aade485b7?auto=format&fit=crop&w=900&q=85" alt="Пустыня">
      <div class="card-body">
        <span class="card-tag">Природа</span>
        <h3>Плато Устюрт</h3>
        <p>Огромное плато с обрывами, каньонами,
        необычными формами рельефа и суровыми
        пустынными пейзажами.</p>
      </div>
    </article>

    <article class="card">
      <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=900&q=85" alt="Озеро">
      <div class="card-body">
        <span class="card-tag">Природа</span>
        <h3>Дельта Амударьи</h3>
        <p>Природная территория, имеющая большое значение
        для водных экосистем, птиц и других животных.</p>
      </div>
    </article>

    <article class="card">
      <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=900&q=85" alt="Пейзаж">
      <div class="card-body">
        <span class="card-tag">История</span>
        <h3>Чилпык</h3>
        <p>Древний памятник, известный как зороастрийская
        дахма. Он расположен на возвышенности
        неподалёку от Амударьи.</p>
      </div>
    </article>
  </div>
</div>
</section>

<section class="dark-section" id="aral">
<div class="container">
  <div class="two-col">
    <div>
      <div class="section-label">Экология и природа</div>
      <h2 class="section-title">Аральское море — история большого изменения</h2>
      <p>
        Аральское море когда-то было одним из крупнейших
        внутренних водоёмов мира. Оно играло важную роль
        в жизни населения Приаралья, рыболовстве и местной
        экономике.
      </p>
      <p>
        Из-за масштабного отвода воды рек Амударьи и Сырдарьи
        на орошение площадь моря резко сократилась. Это привело
        к серьёзным экологическим и социальным последствиям.
      </p>
      <p>
        Сегодня восстановление экосистем Приаралья,
        посадка саксаула на высохшем дне и поддержка жителей
        региона остаются важными задачами.
      </p>
    </div>
    <img class="photo" src="https://images.unsplash.com/photo-1473116763249-2faaef81ccda?auto=format&fit=crop&w=1000&q=85" alt="Пейзаж водоёма">
  </div>
</div>
</section>

<section id="culture">
<div class="container">
  <div class="section-label">Наследие народа</div>
  <h2 class="section-title">Культура и традиции</h2>
  <p class="section-intro">
    Культура каракалпакского народа формировалась на протяжении
    многих поколений. Она отражается в музыке, устном творчестве,
    ремёслах, одежде и семейных традициях.
  </p>
  <div class="cards">
    <article class="card">
      <img src="https://images.unsplash.com/photo-1513364776144-60967b0f800f?auto=format&fit=crop&w=900&q=85" alt="Искусство">
      <div class="card-body">
        <h3>Народное искусство</h3>
        <p>Орнаменты, вышивка, ковроткачество и декоративные
        изделия являются важной частью культурного наследия.</p>
      </div>
    </article>
    <article class="card">
      <img src="https://images.unsplash.com/photo-1516280440614-37939bbacd81?auto=format&fit=crop&w=900&q=85" alt="Музыка">
      <div class="card-body">
        <h3>Музыка и фольклор</h3>
        <p>Народные песни, музыкальные инструменты,
        сказания и эпические произведения передают
        память поколений.</p>
      </div>
    </article>
    <article class="card">
      <img src="https://images.unsplash.com/photo-1529139574466-a303027c1d8b?auto=format&fit=crop&w=900&q=85" alt="Одежда">
      <div class="card-body">
        <h3>Национальная одежда</h3>
        <p>Традиционные костюмы отличаются орнаментами,
        тканями и деталями, отражающими местные
        обычаи и эстетические представления.</p>
      </div>
    </article>
  </div>
</div>
</section>

<section class="dark-section" id="food">
<div class="container">
  <div class="section-label">Вкус региона</div>
  <h2 class="section-title">Национальная кухня</h2>
  <p class="section-intro">
    Кулинарные традиции Каракалпакстана связаны с историей,
    природными условиями и образом жизни населения.
  </p>
  <div class="cards">
    <div class="food-card">
      <h3>Бешбармак</h3>
      <p>Блюдо из мяса и теста, известное в кухнях
      многих народов Центральной Азии.</p>
    </div>
    <div class="food-card">
      <h3>Гумма</h3>
      <p>Популярная жареная выпечка с различными
      начинками.</p>
    </div>
    <div class="food-card">
      <h3>Плов</h3>
      <p>Рисовое блюдо с мясом, морковью и специями,
      распространённое в регионе.</p>
    </div>
    <div class="food-card">
      <h3>Шурпа</h3>
      <p>Наваристый суп, который готовят из мяса,
      овощей и ароматных приправ.</p>
    </div>
    <div class="food-card">
      <h3>Лепёшки</h3>
      <p>Традиционный хлеб занимает важное место
      на семейном столе.</p>
    </div>
    <div class="food-card">
      <h3>Молочные продукты</h3>
      <p>Кисломолочные продукты и напитки
      также являются частью местных пищевых традиций.</p>
    </div>
  </div>
</div>
</section>

<section id="gallery">
<div class="container">
  <div class="section-label">Визуальное путешествие</div>
  <h2 class="section-title">Галерея Каракалпакстана</h2>
  <p class="section-intro">
    Фотографии природы, архитектуры и жизни региона.
    Обрати внимание: пока здесь стоят демонстрационные
    фотографии, не все они изображают именно Каракалпакстан.
  </p>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?auto=format&fit=crop&w=800&q=85" alt="Пейзаж 1">
    <img src="https://images.unsplash.com/photo-1470770841072-f978cf4d019e?auto=format&fit=crop&w=800&q=85" alt="Пейзаж 2">
    <img src="https://images.unsplash.com/photo-1501785888041-af3ef285b470?auto=format&fit=crop&w=800&q=85" alt="Пейзаж 3">
    <img src="https://images.unsplash.com/photo-1518005020951-eccb494ad742?auto=format&fit=crop&w=800&q=85" alt="Архитектура">
    <img src="https://images.unsplash.com/photo-1533158326339-7f3cf2404354?auto=format&fit=crop&w=800&q=85" alt="Древнее сооружение">
    <img src="https://images.unsplash.com/photo-1473116763249-2faaef81ccda?auto=format&fit=crop&w=800&q=85" alt="Вода и природа">
  </div>
</div>
</section>

<section class="dark-section">
<div class="container">
  <div class="section-label">Узнай больше</div>
  <h2 class="section-title">Интересные факты</h2>
  <div class="fact-grid">
    <div class="fact">
      <strong>Нукус</strong>
      Город является столицей Каракалпакстана и важным
      культурным центром.
    </div>
    <div class="fact">
      <strong>Устюрт</strong>
      Плато известно необычными обрывами и
      впечатляющими ландшафтами.
    </div>
    <div class="fact">
      <strong>Миздахкан</strong>
      Археологический комплекс хранит следы
      разных исторических эпох.
    </div>
    <div class="fact">
      <strong>Аральское море</strong>
      Его экологическая история стала известна
      далеко за пределами Центральной Азии.
    </div>
    <div class="fact">
      <strong>Амударья</strong>
      Река исторически имела огромное значение
      для земледелия и жизни региона.
    </div>
    <div class="fact">
      <strong>Музей Савицкого</strong>
      Нукус известен художественным музеем
      с уникальными коллекциями.
    </div>
  </div>
</div>
</section>

<section id="quiz">
<div class="container">
  <div class="section-label">Проверь себя</div>
  <h2 class="section-title">Викторина о Каракалпакстане</h2>
  <p class="section-intro">Ответь на вопросы и проверь свои знания!</p>
  <div class="quiz">
    <h3 id="question">Вопрос 1: Как называется столица Каракалпакстана?</h3>
    <div id="answers"></div>
    <p id="quiz-result"></p>
    <button class="btn" id="next-question" onclick="nextQuestion()">Следующий вопрос →</button>
  </div>
</div>
</section>
</main>

<footer>
  <h2>QARAQALPAQSTAN</h2>
  <p>Край древней истории, великой культуры и удивительной природы.</p>
  <div class="footer-links">
    <a href="#home">Главная</a>
    <a href="#history">История</a>
    <a href="#places">Достопримечательности</a>
    <a href="#culture">Культура</a>
    <a href="#gallery">Галерея</a>
  </div>
  <p>© 2026 — Информационный проект о Каракалпакстане.</p>
</footer>

<button class="top-button" onclick="window.scrollTo({top:0,behavior:'smooth'})" aria-label="Наверх">↑</button>

<script>
const searchInput = document.getElementById("place-search");
searchInput.addEventListener("input", function() {
  const search = this.value.toLowerCase();
  document.querySelectorAll("#place-cards .card").forEach(card => {
    card.style.display = card.innerText.toLowerCase().includes(search)
      ? "block" : "none";
  });
});

const questions = [
  {
    q: "Как называется столица Каракалпакстана?",
    a: ["Самарканд", "Нукус", "Бухара", "Хива"],
    correct: 1
  },
  {
    q: "Какая река имеет большое значение для региона?",
    a: ["Амударья", "Волга", "Дунай", "Нил"],
    correct: 0
  },
  {
    q: "Какой известный музей находится в Нукусе?",
    a: ["Лувр", "Эрмитаж", "Музей Савицкого", "Прадо"],
    correct: 2
  },
  {
    q: "Как называется известное плато региона?",
    a: ["Тибет", "Устюрт", "Памир", "Декан"],
    correct: 1
  },
  {
    q: "С каким экологическим кризисом связан регион?",
    a: ["Исчезновение Аральского моря", "Извержение вулкана", "Ледники Альп", "Тайфуны"],
    correct: 0
  }
];

let currentQuestion = 0;
let score = 0;
let answered = false;

function showQuestion() {
  answered = false;
  const q = questions[currentQuestion];
  document.getElementById("question").textContent =
    "Вопрос " + (currentQuestion + 1) + ": " + q.q;
  document.getElementById("quiz-result").textContent = "";
  document.getElementById("next-question").textContent =
    currentQuestion === questions.length - 1 ? "Посмотреть результат" : "Следующий вопрос →";

  const answers = document.getElementById("answers");
  answers.innerHTML = "";

  q.a.forEach((answer, index) => {
    const button = document.createElement("button");
    button.textContent = answer;
    button.onclick = () => checkAnswer(index, button);
    answers.appendChild(button);
  });
}

function checkAnswer(index, button) {
  if (answered) return;
  answered = true;

  const correct = questions[currentQuestion].correct;
  if (index === correct) {
    score++;
    document.getElementById("quiz-result").textContent = "Правильно! Отличная работа!";
  } else {
    document.getElementById("quiz-result").textContent =
      "Не совсем. Правильный ответ: " + questions[currentQuestion].a[correct];
  }
}

function nextQuestion() {
  if (!answered) {
    document.getElementById("quiz-result").textContent =
      "Сначала выбери ответ!";
    return;
  }

  currentQuestion++;

  if (currentQuestion >= questions.length) {
    document.getElementById("question").textContent =
      "Викторина завершена!";
    document.getElementById("answers").innerHTML = "";
    document.getElementById("quiz-result").textContent =
      "Твой результат: " + score + " из " + questions.length + ". Спасибо за участие!";
    document.getElementById("next-question").textContent = "Пройти ещё раз";
    document.getElementById("next-question").onclick = () => {
      currentQuestion = 0;
      score = 0;
      document.getElementById("next-question").onclick = nextQuestion;
      showQuestion();
    };
    return;
  }

  showQuestion();
}

showQuestion();
</script>

</body>
</html>
