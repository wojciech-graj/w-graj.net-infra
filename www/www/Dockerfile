FROM debian:trixie-slim AS build

ADD --checksum=sha256:e9bc9e6b2eb715e8c0c929f3dcb5fc1923be13f37599b09c293c66d354e88686 \
 https://github.com/plantuml/plantuml/releases/download/v1.2026.10/plantuml-1.2026.10.jar /usr/share/java/plantuml-1.2026.10.jar

ADD https://github.com/wojciech-graj/.emacs.d.git /root/.emacs.d

RUN apt-get update \
 && xargs -a /root/.emacs.d/packages.txt \
 apt-get install -y --no-install-recommends \
 emacs-nox \
 && rm -rf /var/lib/apt/lists/*

RUN emacs --batch --script /root/.emacs.d/init.el

ADD https://github.com/wojciech-graj/w-graj.net.git /src/w-graj.net

RUN WEBSITE_BASE_DIRECTORY=/src/w-graj.net \
 WEBSITE_PUBLISHING_DIRECTORY=/src/out.w-graj.net \
 emacs --batch \
 --script /root/.emacs.d/init.el \
 --execute "(setq enable-local-variables :all)" \
 --execute "(org-publish-project \"website\")"

FROM httpd:2-trixie

COPY --from=res . /usr/local/apache2/htdocs
COPY --from=build /src/out.w-graj.net /usr/local/apache2/htdocs
COPY httpd.conf /usr/local/apache2/conf/httpd.conf
COPY httpd-custom.conf /usr/local/apache2/conf/extra/httpd-custom.conf
