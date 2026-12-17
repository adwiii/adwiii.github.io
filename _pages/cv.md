---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

My legal name is Alan, which may appear in some places that show given name, e.g. [ORCID](https://orcid.org/0000-0001-9803-8303); I have always gone by Trey.

---

# Education
## University of Virginia 2019-2025
* Ph.D. Computer Science
  * Dissertation: *Bridging the Semantic Gap between Autonomous Vehicle Requirements and Complex Sensor Data* [\[link\]](https://doi.org/10.18130/1fsd-jt85)
  * Co-advised Dr. [Sebastian Elbaum](https://www.cs.virginia.edu/~se4ja/) and Dr. [Kevin Sullivan](https://engineering.virginia.edu/faculty/kevin-sullivan)

## University of Virginia 2019-2022
* M. Computer Science (MCS)

## North Carolina State University 2015-2019
* B.S. in Computer Science
* B.S. in Electrical Engineering
* B.S. in Computer Engineering
* Minor in Mathematics

*Honors*: Graduated Valedictorian and Summa Cum Laude

---

# Work experience
* Fall 2025-Present: Assistant Professor, Computer Science
  * [William & Mary](https://www.wm.edu)

* Fall 2019-Summer 2025: Research Assistant 
  * [LESS Lab](https://less-lab-uva.github.io/) at University of Virginia
  * Co-advised by Dr. [Sebastian Elbaum](https://www.cs.virginia.edu/~se4ja/) and Dr. [Kevin Sullivan](https://engineering.virginia.edu/faculty/kevin-sullivan)

* Spring 2018-Spring 2019: Research Assistant
  * [Theory in Practice Lab](https://www.cs.utah.edu/~sullivan/#!/) at North Carolina State University
  * Advised by Dr. Blair D. Sullivan

* Summer 2016, Summer 2017: Software Development Internship
  * Fidelity Investments, Durham, NC
  * Java development, unit testing, and performance analysis
  
* November 2015-May 2019: Android Developer
  * Bamboo Mobile Health, Raleigh, NC
  * Developed and maintained the MS101.me app

---

# [Publications](/publications)

{% assign full_venues = '' | split: '' %}
{% for pub in site.publications reversed %}
{% if pub.journal != true and pub.paper_type == 'FULL' %}
{% assign venueName = pub.series | split: '_' %}
{% assign full_venues = full_venues | concat: venueName %}
{% endif %}
{% endfor %}
{% assign full_venues = full_venues | uniq %}

{% assign short_venues = '' | split: '' %}
{% for pub in site.publications reversed %}
{% if pub.journal != true and pub.paper_type != 'FULL' %}
{% assign venueName = pub.series | split: '_' %}
{% assign short_venues = short_venues | concat: venueName %}
{% endif %}
{% endfor %}
{% assign short_venues = short_venues | uniq %}

{% assign journals = '' | split: '' %}
{% for pub in site.publications reversed %}
{% if pub.journal == true %}
{% assign venueName = pub.venue | split: 'ZZQXZZ' %}
{% assign journals = journals | concat: venueName %}
{% endif %}
{% endfor %}
{% assign journals = journals | uniq %}

My work has appeared in the following venues:

Full Conference Papers:
<ul>
{% for venue in full_venues %}

  <li>{{venue}}:
  {% for pub in site.publications %}
    {% if pub.series == venue and pub.journal != true and pub.paper_type == 'FULL' %}
    <a href="{{pub.permalink}}">{{pub.short_year}}</a>
    {% endif %}
  {% endfor %}
  </li>
{% endfor %}
</ul>


Journals:
<ul>
{% for journal in journals %}
  <li>{{journal}}:
  {% for pub in site.publications %}
    {% if pub.venue == journal and pub.journal == true %}
    <a href="{{pub.permalink}}">{{pub.year}}</a>
    {% endif %}
  {% endfor %}
  </li>
{% endfor %}
</ul>

Short Papers:
<ul>
{% for venue in short_venues %}

  <li>{{venue}}:
  {% for pub in site.publications %}
    {% if pub.series == venue and pub.journal != true and pub.venue_type != 'FULL' %}
    <a href="{{pub.permalink}}">{{pub.short_year}}</a>
    {% endif %}
  {% endfor %}
  </li>
{% endfor %}
</ul>

Full publication list:
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
  
---

# [Talks](/talks)
<p>
  <details>
    <summary>Show {{ site.talks.size }} Talks</summary>
    <ul>{% for post in site.talks reversed %}
      {% include archive-single-talk-cv.html %}
    {% endfor %}</ul>
  </details>
</p>
  
---

# [Teaching](/teaching)
<p>
<details>
    <summary>Show {{ site.teaching.size }} Courses</summary>
    <ul>{% for post in site.teaching reversed %}
      {% include archive-single-teaching.html %}
    {% endfor %}</ul>
  </details>
</p>

---

# Awards
## Academic
* Copenhaver Charitable Trust Bicentennial Fellowship (2024-2025)
  * University of Virginia School of Engineering and Applied Science
* Outstanding Graduate Research Award (2024)
  * University of Virginia Department of Computer Science
* All-University Graduate Teaching Award (2022-2023)
  * University of Virginia
* Most Promising Research Award (2022)
  * University of Virginia Computer Science Research Symposium
* Best Presentation Award (2020)
  * University of Virginia Computer Science Research Symposium
* Dean's Scholar Fellowship (2019-2024)
  * University of Virginia School of Engineering and Applied Science
* Dr. Donald L. Bitzer Creativity Award (2019)
  * North Carolina State University Department of Computer Science
* University Honors Program (2019)
  * North Carolina State University
* Computer Science Honors Program (2019)
  * North Carolina State University Department of Computer Science
* Phi Kappa Phi Honor Society (2018)
* Tau Beta Pi Engineering Honor Society (2017)
* IEEE-Eta Kappa Nu Honor Society (IEEE-HKN) (2016)

## Extracurricular
* [*FIRST* Tech Challenge](https://www.firstinspires.org/robotics/ftc) Global [Volunteer of the Year](https://www.firstinspires.org/resources/library/volunteer-of-the-year-award) (2021)
* *FIRST* North Carolina [Guilford County District Event](https://youtu.be/UJb6Lta9QqI?si=BZfyL70L6zd9tMVL&t=60) Volunteer Award (2019)
* Eagle Scout (2013)

---

# Mentorship
### William & Mary
* [Robiul Islam](https://robiulislam1997.github.io/) - PhD Advisor 2025-
* [Fahmida Hossain](https://srabonyfahmida.github.io/) - PhD Advisor 2025-
* Jingyang Chen - Undergraduate Honors Thesis Advisor AY 2026-27 
* Governor's School of Science and Technology [Research Mentor](https://gsst.nhrec.org/senior-research) - AY2026-27
* Linwood Bailey - Monroe Scholars Undergraduate Research Summer Program 2026

### UVA
* Yili Bai, Johann Mission, Mathushan Mathyvannan, Zachariah Risheq - Summer 2024
  * Supported undergrad research on benchmarking autonomous systems
  * Work culminated in [FSE-DEMO'25 Publication](/publication/2025-06-20-steer_future)
* [Garrett Christian](https://www.linkedin.com/in/garrett-christian/) - 2022
  * Master's at UVA - Work culminated in [ICSE'23 Publication](/publication/2023-5-20-semantic-lidar-fuzzing)

# Academic Service
Time periods reflect that of the service. For Journals, the number of paper reviews are specified; Program Committee service omits the number of papers reviewed.

## Reviews & Program Committees
* Spring 2027
  * **Program Committee** - 36th ACM SIGSOFT International Symposium on Software Testing and Analysis [(ISSTA'27)](https://conf.researchr.org/track/issta-2027/issta-2027-research-papers)
  * **Program Committee** - 34th IEEE International Conference on Software Analysis, Evolution and Reengineering Doctoral Symposium Track [(SANER-Doctoral'27)](https://conf.researchr.org/track/saner-2027/saner-2027-doctoral-symposium-track)
  * **Reviewer** - 1x ACM Transactions on Software Engineering and Methodology (TOSEM)
* Fall 2026
  * **Program Committee** - 2027 ACM International Conference on the Foundations of Software Engineering [(FSE'27)](https://conf.researchr.org/committee/fse-2027/fse-2027-papers-program-committee)
  * **Reviewer** - 6x ACM Transactions on Software Engineering and Methodology (TOSEM)
  * **Reviewer** - 4x IEEE Transactions on Software Engineering (TSE)
  * **Reviewer** - 1x IEEE International Conference on Robotics and Automation (ICRA'27)
* Spring 2026
  * **Program Committee** - ICSME 2026 ICSME Replication and Negative Results Track [(ICSEME'26 - RENE)](https://conf.researchr.org/committee/icsme-2026/icsme-2026-replication-and-negative-results-program-committee)
  * **Reviewer** - 1x Empirical Software Engineering
  * **Reviewer** - 1x Future Transportation
  * **Reviewer** - 2x IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS'26)
  * **Reviewer** - 6x ACM Transactions on Software Engineering and Methodology (TOSEM)
  * **Reviewer** - 4x IEEE Transactions on Software Engineering (TSE)
* Fall 2025 
  * **Program Committee** - 3rd IEEE International Workshop on Reliable and Secure AI for Software Engineering (ReSAISE'25) 
  * **Reviewer** - 2x IEEE International Conference on Robotics and Automation (ICRA'26)
  * **Reviewer** - 1x The Journal of Systems & Software (JSS)
  * **Reviewer** - 3x ACM Transactions on Software Engineering and Methodology (TOSEM)
* Spring 2025
  * **Program Committee** - ICSE'25 Software Engineering for Autonomous Driving Systems Workshop (SE4ADS'25)
  * **Reviewer** - 1x IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS'25)
* Fall 2024
  * **Reviewer** - International Conference on Software Engineering Research Track Shadow Program Committee (ICSE-Shadow'25)
  * **Reviewer** - 1x IEEE Transactions on Software Engineering (TSE)
* Spring 2024
  * **Reviewer** - 1x IEEE Transactions on Software Engineering (TSE)
  * **Reviewer** - 1x IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS'24)
  * **Reviewer** - 1x International Journal of Robotics Research (IJRR)
* Fall 2021
  * **Reviewer** - 1x IEEE International Conference on Robotics and Automation (ICRA'22)

# *FIRST* Robotics

{% capture source %}{% include_relative first.md %}{% endcapture %}
{{ source | split: "---" | last }}