---
title: Philly Community Wireless

# The `segments` param will generate homepage segments (vertically stacked sections of the page).
# For the supported segment templates and required params, see README.md#segments
segments:
  - template: three-button-call-to-action
    heading_level: 1
    title: "Únete a nosotros para construir acceso a Internet para todos."
    sections:
      - photo: "/images/IMG_6878.jpg"
        photo_alt_text: "Un dispositivo de punto de acceso blanco en un poste, con el cielo de fondo."
        text: "**¡Conéctate!** Únete a nuestra red y usa nuestro servicio de Wi-Fi en tu hogar, tu organización o un espacio verde de tu comunidad."
        button_text: Nuestro Wi-Fi
        button_href: "/es/getconnected"
      - photo: "/images/web updates/somerset-install.jpg"
        photo_alt_text: "Cuatro voluntarios de PCW en el techo de una casa adosada, uno subido a una escalera junto a la chimenea sosteniendo una antena."
        text: "**¡Participa!** Hazte voluntario para ayudar a construir nuestras redes de Internet, aprender nuevas destrezas y marcar la diferencia en nuestra comunidad."
        button_text: Hazte voluntario
        button_href: "/es/volunteer"
      - photo: "/images/web updates/Signage_Collazo.jpg"
        photo_alt_text: "Un letrero de PCW que dice Free Wifi Available Here (Wifi gratis disponible aquí), con la información de contacto de PCW y los logotipos de las organizaciones aliadas."
        text: "**¡Apóyanos!** Apoya nuestro trabajo para brindar acceso esencial a Internet a personas y familias de Filadelfia."
        button_text: Apóyanos
        button_href: "/es/support"

  # # Responsive three-column icons
  # - template: icons
  #   icons:
  #     - icon: fas fa-laptop-code
  #       text: Fomentamos la alfabetización tecnológica
  #     - icon: fas fa-wifi
  #       text: Ampliamos el acceso a Internet
  #     - icon: fas fa-people-carry
  #       text: Construimos autonomía comunitaria
  #   class: dn # Hide on mobile

  # Volunteer CTA
  - template: call-to-action-photo-right
    text: "**Philly Community Wireless** está construyendo redes inalámbricas de Internet controladas por la comunidad en Filadelfia. Nuestro objetivo es ofrecer un nivel básico de acceso a Internet para todos, que mejore la calidad de vida hoy y prepare a las comunidades para un mañana más saludable y próspero."
    photo: "/images/web updates/clearfield-install.jpg"
    photo_alt_text: "4 voluntarios de PCW en un techo; uno de ellos usa un taladro para fijar el poste donde está el dispositivo de punto de acceso."
    button: 
      button_text: "Qué hacemos"
      button_href: "/es/about/"
      # no_button_arrow: "true"

    class: bg-light-gray

  # Divider
  # - template: divider

  # Simple heading
  # - template: heading
    # text: Nuestro trabajo actual

  # Norris Square project
  - template: call-to-action-map
    # heading: Red del norte de Filadelfia
    text: "Nuestra red inalámbrica comunitaria se encuentra actualmente en el norte de Filadelfia, con un enfoque en **Norris Square, Fairhill y Kensington**. Si vives en los códigos postales 19122, 19133 o 19134, ¡comunícate con nosotros! Mira nuestro mapa para ver más detalles sobre dónde puedes encontrarnos y conectarte."
    link:
      text: Dónde estamos
      href: /es/networkmap
    class: bg-light-gray

  # Video embed
  # - template: video
  #   src: https://www.youtube-nocookie.com/embed/WT58-8Rs7Pk
  #   title: Video promocional de Philly Community Wireless producido por Big Picture Alliance.
  #   text: Conoce más sobre el proyecto
  #   header: 
  #     text: "Nuestra historia"
  #     class: tc
  #   class: pv4

  # stack
  # - template: call-to-action-vertical
  #   heading1: "Únete a nuestro equipo de voluntarios"
  #   text1: "Los voluntarios pueden encargarse de todo, desde instalar antenas hasta administrar la red, desarrollar software, hacer alcance comunitario y mucho más" 
  #   link1: 
  #     text: "Participa"
  #     href: "/es/volunteer/"
  #   heading2: "Apoya el proyecto"
  #   text2: "Tu dinero se destinará a equipos de red, herramientas, materiales de capacitación y al pago de nuestro personal." 
  #   link2: 
  #     text: "Dona"
  #     href: "https://phillycommunitywireless.wedid.it"
  #     class: bg-green white


  # Volunteer CTA
  # - template: call-to-action
  #   heading: Únete a nuestro equipo de voluntarios
  #   text: Los voluntarios pueden encargarse de todo, desde instalar antenas hasta administrar la red, desarrollar software, hacer alcance comunitario y mucho más.
  #   link:
  #     text: Participa
  #     href: /es/volunteer/
  #   class: color-pcw-dark-blue

  # # Divider
  # - template: divider
  #   narrow: true

  # # Donate
  # - template: call-to-action
  #   heading: Apoya el proyecto
  #   text: Tu dinero se destinará a equipos de red, herramientas, materiales de capacitación y al pago de nuestro personal.
  #   link:
  #     text: Dona
  #     href: https://phillycommunitywireless.wedid.it
  #     class: bg-green white
  #   class: color-pcw-dark-blue

  # newsletter 
  - template: newsletter-verbose
    title: Mantente en contacto
    subtitle: Suscríbete para mantenerte al día sobre Philly Community Wireless y los recursos digitales en Filadelfia.

  # Image
  - template: image
    src: "/images/web updates/somerset-pw.jpg"
    alt: Tres personas instalan una antena de Wi-Fi en un techo plano, con el barrio y el horizonte de la ciudad al fondo.
    class: display-img-bottom-center
---
