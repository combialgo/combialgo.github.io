{%- if include.lang == "en" -%}
  {%- assign weekdays = "Monday, Feb 15|Tuesday, Feb 16|Wednesday, Feb 17|Thursday, Feb 18|Friday, Feb 19" | split: "|" -%}
  {%- assign welcome = "Welcome" -%}
  {%- assign lunch = "Lunch (on your own)" -%}
  {%- assign discussion = "Group discussion" -%}
  {%- assign recitation = "Recitation" -%}
  {%- assign dorm = "Dorm check-in" -%}
  {%- assign banquet = "Banquet" -%}
  {%- assign lecture = "Lecture" -%}
  {%- assign hour = "1 hr" -%}
  {%- assign long_hour = "1.5 hrs" -%}
  {%- assign week_label = "Daily timetable" -%}
{%- else -%}
  {%- assign weekdays = "2월 15일 월요일|2월 16일 화요일|2월 17일 수요일|2월 18일 목요일|2월 19일 금요일" | split: "|" -%}
  {%- assign welcome = "개회" -%}
  {%- assign lunch = "점심 (개별 식사)" -%}
  {%- assign discussion = "조별 토론" -%}
  {%- assign recitation = "문제풀이" -%}
  {%- assign dorm = "기숙사 입실" -%}
  {%- assign banquet = "만찬" -%}
  {%- assign lecture = "강의" -%}
  {%- assign hour = "1시간" -%}
  {%- assign long_hour = "1시간 30분" -%}
  {%- assign week_label = "일자별 시간표" -%}
{%- endif -%}

<div class="schedule-table-wrap" lang="{{ include.lang }}">
  <table class="timetable schedule-desktop" border="0" cellpadding="0" cellspacing="0">
    <col class="schedule-time-col">
    <col span="5" class="schedule-day-col">
    <col class="schedule-time-col">
    <thead>
      <tr>
        <th></th>
        <th>{{ weekdays[0] }}</th>
        <th>{{ weekdays[1] }}</th>
        <th>{{ weekdays[2] }}</th>
        <th>{{ weekdays[3] }}</th>
        <th>{{ weekdays[4] }}</th>
        <th></th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="xl65">09:30</td>
        <td></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 2<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 4<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 6<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 8<br><span>({{ hour }})</span></td>
        <td class="xl68">09:30</td>
      </tr>
      <tr>
        <td class="xl65">09:45</td>
        <td></td>
        <td class="xl68">09:45</td>
      </tr>
      <tr>
        <td class="xl65">10:00</td>
        <td></td>
        <td class="xl68">10:00</td>
      </tr>
      <tr>
        <td class="xl65">10:15</td>
        <td></td>
        <td class="xl68">10:15</td>
      </tr>
      <tr>
        <td class="xl65">10:30</td>
        <td colspan="5"></td>
        <td class="xl68">10:30</td>
      </tr>
      <tr>
        <td class="xl65">10:45</td>
        <td></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 2<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 4<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 6<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 8<br><span>({{ hour }})</span></td>
        <td class="xl68">10:45</td>
      </tr>
      <tr>
        <td class="xl65">11:00</td>
        <td></td>
        <td class="xl68">11:00</td>
      </tr>
      <tr>
        <td class="xl65">11:15</td>
        <td></td>
        <td class="xl68">11:15</td>
      </tr>
      <tr>
        <td class="xl65">11:30</td>
        <td></td>
        <td class="xl68">11:30</td>
      </tr>
      <tr>
        <td class="xl65">11:45</td>
        <td colspan="5"></td>
        <td class="xl68">11:45</td>
      </tr>
      <tr>
        <td class="xl65">12:00</td>
        <td></td>
        <td class="schedule-event schedule-event--break" colspan="4" rowspan="6">{{ lunch }}</td>
        <td class="xl68">12:00</td>
      </tr>
      <tr>
        <td class="xl65">12:15</td>
        <td></td>
        <td class="xl68">12:15</td>
      </tr>
      <tr>
        <td class="xl65">12:30</td>
        <td></td>
        <td class="xl68">12:30</td>
      </tr>
      <tr>
        <td class="xl65">12:45</td>
        <td></td>
        <td class="xl68">12:45</td>
      </tr>
      <tr>
        <td class="xl65">13:00</td>
        <td></td>
        <td class="xl68">13:00</td>
      </tr>
      <tr>
        <td class="xl65">13:15</td>
        <td></td>
        <td class="xl68">13:15</td>
      </tr>
      <tr>
        <td class="xl65">13:30</td>
        <td></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 3<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 5<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 7<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--recitation" rowspan="4">{{ recitation }}<br><span>({{ hour }})</span></td>
        <td class="xl68">13:30</td>
      </tr>
      <tr>
        <td class="xl65">13:45</td>
        <td></td>
        <td class="xl68">13:45</td>
      </tr>
      <tr>
        <td class="xl65">14:00</td>
        <td class="schedule-event schedule-event--welcome winter-welcome">{{ welcome }}</td>
        <td class="xl68">14:00</td>
      </tr>
      <tr>
        <td class="xl65">14:15</td>
        <td class="schedule-event schedule-event--a" rowspan="6">Gwenaël Joret<br>{{ lecture }} 1<br><span>({{ long_hour }})</span></td>
        <td class="xl68">14:15</td>
      </tr>
      <tr>
        <td class="xl65">14:30</td>
        <td colspan="4"></td>
        <td class="xl68">14:30</td>
      </tr>
      <tr>
        <td class="xl65">14:45</td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 3<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 5<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 7<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--a" rowspan="4">Gwenaël Joret<br>{{ lecture }} 9<br><span>({{ hour }})</span></td>
        <td class="xl68">14:45</td>
      </tr>
      <tr>
        <td class="xl65">15:00</td>
        <td class="xl68">15:00</td>
      </tr>
      <tr>
        <td class="xl65">15:15</td>
        <td class="xl68">15:15</td>
      </tr>
      <tr>
        <td class="xl65">15:30</td>
        <td class="xl68">15:30</td>
      </tr>
      <tr>
        <td class="xl65">15:45</td>
        <td colspan="5"></td>
        <td class="xl68">15:45</td>
      </tr>
      <tr>
        <td class="xl65">16:00</td>
        <td class="schedule-event schedule-event--b" rowspan="6">Szymon Toruńczyk<br>{{ lecture }} 1<br><span>({{ long_hour }})</span></td>
        <td class="schedule-event schedule-event--discussion" colspan="3" rowspan="4">{{ discussion }}<br><span>({{ hour }})</span></td>
        <td class="schedule-event schedule-event--b" rowspan="4">Szymon Toruńczyk<br>{{ lecture }} 9<br><span>({{ hour }})</span></td>
        <td class="xl68">16:00</td>
      </tr>
      <tr>
        <td class="xl65">16:15</td>
        <td class="xl68">16:15</td>
      </tr>
      <tr>
        <td class="xl65">16:30</td>
        <td class="xl68">16:30</td>
      </tr>
      <tr>
        <td class="xl65">16:45</td>
        <td class="xl68">16:45</td>
      </tr>
      <tr>
        <td class="xl65">17:00</td>
        <td class="schedule-event schedule-event--recitation" colspan="3" rowspan="4">{{ recitation }}<br><span>({{ hour }})</span></td>
        <td></td>
        <td class="xl68">17:00</td>
      </tr>
      <tr>
        <td class="xl65">17:15</td>
        <td></td>
        <td class="xl68">17:15</td>
      </tr>
      <tr>
        <td class="xl65">17:30</td>
        <td class="schedule-event schedule-event--break" rowspan="2">{{ dorm }}</td>
        <td></td>
        <td class="xl68">17:30</td>
      </tr>
      <tr>
        <td class="xl65">17:45</td>
        <td></td>
        <td class="xl68">17:45</td>
      </tr>
      <tr>
        <td class="xl65">18:00</td>
        <td colspan="3"></td>
        <td class="schedule-event schedule-event--break" rowspan="12">{{ banquet }}</td>
        <td></td>
        <td class="xl68">18:00</td>
      </tr>
      <tr>
        <td class="xl65">18:15</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">18:15</td>
      </tr>
      <tr>
        <td class="xl65">18:30</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">18:30</td>
      </tr>
      <tr>
        <td class="xl65">18:45</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">18:45</td>
      </tr>
      <tr>
        <td class="xl65">19:00</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">19:00</td>
      </tr>
      <tr>
        <td class="xl65">19:15</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">19:15</td>
      </tr>
      <tr>
        <td class="xl65">19:30</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">19:30</td>
      </tr>
      <tr>
        <td class="xl65">19:45</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">19:45</td>
      </tr>
      <tr>
        <td class="xl65">20:00</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">20:00</td>
      </tr>
      <tr>
        <td class="xl65">20:15</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">20:15</td>
      </tr>
      <tr>
        <td class="xl65">20:30</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">20:30</td>
      </tr>
      <tr>
        <td class="xl65">20:45</td>
        <td colspan="3"></td>
        <td></td>
        <td class="xl68">20:45</td>
      </tr>
      <tr>
        <td class="xl65">21:00</td>
        <td colspan="5"></td>
        <td class="xl68">21:00</td>
      </tr>
    </tbody>
  </table>
</div>

<div class="schedule-mobile" lang="{{ include.lang }}" aria-label="{{ week_label }}">
  <section class="schedule-day">
    <h3>{{ weekdays[0] }}</h3>
    <div class="schedule-card schedule-card--welcome winter-welcome"><time>14:00-14:15</time><span>{{ welcome }}</span></div>
    <div class="schedule-card schedule-card--a"><time>14:15-15:45</time><span>Gwenaël Joret<br>{{ lecture }} 1</span></div>
    <div class="schedule-card schedule-card--b"><time>16:00-17:30</time><span>Szymon Toruńczyk<br>{{ lecture }} 1</span></div>
    <div class="schedule-card schedule-card--break"><time>17:30-18:00</time><span>{{ dorm }}</span></div>
  </section>

  <section class="schedule-day">
    <h3>{{ weekdays[1] }}</h3>
    <div class="schedule-card schedule-card--a"><time>09:30-10:30</time><span>Gwenaël Joret<br>{{ lecture }} 2</span></div>
    <div class="schedule-card schedule-card--b"><time>10:45-11:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 2</span></div>
    <div class="schedule-card schedule-card--break"><time>12:00-13:30</time><span>{{ lunch }}</span></div>
    <div class="schedule-card schedule-card--a"><time>13:30-14:30</time><span>Gwenaël Joret<br>{{ lecture }} 3</span></div>
    <div class="schedule-card schedule-card--b"><time>14:45-15:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 3</span></div>
    <div class="schedule-card schedule-card--discussion"><time>16:00-17:00</time><span>{{ discussion }}</span></div>
    <div class="schedule-card schedule-card--recitation"><time>17:00-18:00</time><span>{{ recitation }}</span></div>
  </section>

  <section class="schedule-day">
    <h3>{{ weekdays[2] }}</h3>
    <div class="schedule-card schedule-card--a"><time>09:30-10:30</time><span>Gwenaël Joret<br>{{ lecture }} 4</span></div>
    <div class="schedule-card schedule-card--b"><time>10:45-11:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 4</span></div>
    <div class="schedule-card schedule-card--break"><time>12:00-13:30</time><span>{{ lunch }}</span></div>
    <div class="schedule-card schedule-card--a"><time>13:30-14:30</time><span>Gwenaël Joret<br>{{ lecture }} 5</span></div>
    <div class="schedule-card schedule-card--b"><time>14:45-15:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 5</span></div>
    <div class="schedule-card schedule-card--discussion"><time>16:00-17:00</time><span>{{ discussion }}</span></div>
    <div class="schedule-card schedule-card--recitation"><time>17:00-18:00</time><span>{{ recitation }}</span></div>
  </section>

  <section class="schedule-day">
    <h3>{{ weekdays[3] }}</h3>
    <div class="schedule-card schedule-card--a"><time>09:30-10:30</time><span>Gwenaël Joret<br>{{ lecture }} 6</span></div>
    <div class="schedule-card schedule-card--b"><time>10:45-11:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 6</span></div>
    <div class="schedule-card schedule-card--break"><time>12:00-13:30</time><span>{{ lunch }}</span></div>
    <div class="schedule-card schedule-card--a"><time>13:30-14:30</time><span>Gwenaël Joret<br>{{ lecture }} 7</span></div>
    <div class="schedule-card schedule-card--b"><time>14:45-15:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 7</span></div>
    <div class="schedule-card schedule-card--discussion"><time>16:00-17:00</time><span>{{ discussion }}</span></div>
    <div class="schedule-card schedule-card--recitation"><time>17:00-18:00</time><span>{{ recitation }}</span></div>
    <div class="schedule-card schedule-card--break"><time>18:00-21:00</time><span>{{ banquet }}</span></div>
  </section>

  <section class="schedule-day">
    <h3>{{ weekdays[4] }}</h3>
    <div class="schedule-card schedule-card--a"><time>09:30-10:30</time><span>Gwenaël Joret<br>{{ lecture }} 8</span></div>
    <div class="schedule-card schedule-card--b"><time>10:45-11:45</time><span>Szymon Toruńczyk<br>{{ lecture }} 8</span></div>
    <div class="schedule-card schedule-card--break"><time>12:00-13:30</time><span>{{ lunch }}</span></div>
    <div class="schedule-card schedule-card--recitation"><time>13:30-14:30</time><span>{{ recitation }}</span></div>
    <div class="schedule-card schedule-card--a"><time>14:45-15:45</time><span>Gwenaël Joret<br>{{ lecture }} 9</span></div>
    <div class="schedule-card schedule-card--b"><time>16:00-17:00</time><span>Szymon Toruńczyk<br>{{ lecture }} 9</span></div>
  </section>
</div>
