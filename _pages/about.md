---
layout: about
title: about
permalink: /
subtitle: Research Intern at the <a href='https://robotics.iiit.ac.in/'>Robotics Research Center (RRC)</a>, <a href='https://www.iiit.ac.in/'>IIIT Hyderabad</a>

profile:
  align: right
  image: Sourabh_Bhosale_Website.jpeg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>18°37'21.8"N  73°39'42.2"E</p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a recent graduate of [MIT World Peace University (MIT-WPU)](https://mitwpu.edu.in/), Pune (B.Tech, Electronics and Communication Engineering) and a Research Intern at the [Robotics Research Center (RRC)](https://robotics.iiit.ac.in/), [IIIT Hyderabad](https://www.iiit.ac.in/), advised by [Dr. Spandan Roy](https://scholar.google.com/citations?user=tUKoUgMAAAAJ&hl=en). I work on dexterous manipulation, teaching robots to infer contact and grasp objects from just RGB cameras and proprioception.

Before this, I competed in ABU Robocon (DD Robocon India) with [MIT Tech Team](https://www.robocon.in/), the Robocon team of MIT-WPU, where I led my [team](https://www.youtube.com/watch?v=9kkgwjXrWwE) in designing and building complete competition robots from scratch each season, across mechanical design, custom electronics, firmware, motor control, and autonomy.

Outside of research, I read books, run the occasional marathon, and I am an amateur audiophile.

<!-- Structured data for search engines: who I am and where I work/studied. -->
<script type="application/ld+json">
  {
    "@context": "https://schema.org",
    "@type": "Person",
    "name": "Sourabh Bhosale",
    "url": "{{ site.url }}{{ site.baseurl }}/",
    "image": "{{ site.url }}{{ site.baseurl }}{{ site.og_image }}",
    "jobTitle": "Research Intern",
    "description": {{ site.description | strip | jsonify }},
    "affiliation": {
      "@type": "ResearchOrganization",
      "name": "Robotics Research Center (RRC), IIIT Hyderabad",
      "alternateName": "RRC",
      "url": "https://robotics.iiit.ac.in/",
      "parentOrganization": {
        "@type": "CollegeOrUniversity",
        "name": "International Institute of Information Technology, Hyderabad",
        "alternateName": "IIIT Hyderabad",
        "url": "https://www.iiit.ac.in/"
      }
    },
    "alumniOf": {
      "@type": "CollegeOrUniversity",
      "name": "MIT World Peace University",
      "alternateName": "MIT-WPU",
      "url": "https://mitwpu.edu.in/"
    },
    "memberOf": {
      "@type": "Organization",
      "name": "MIT Tech Team",
      "alternateName": ["MTT", "MIT-WPU Tech Team"],
      "description": "Robocon team of MIT World Peace University",
      "url": "https://www.robocon.in/"
    },
    "knowsAbout": ["Robotics", "Dexterous manipulation", "Contact perception", "Embedded robotics", "Robocon"],
    "sameAs": [
      "https://github.com/{{ site.data.socials.github_username }}",
      "https://www.linkedin.com/in/{{ site.data.socials.linkedin_username }}",
      "https://scholar.google.com/citations?user={{ site.data.socials.scholar_userid }}"
    ]
  }
</script>
