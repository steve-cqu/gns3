# Patch Server node — the estate's package source, for the patch-management activity.
# See gns3-dev/notes/patch-management-activity.md.
#
# WHY THIS NODE EXISTS. Patching is an operations topic network labs rarely cover, because
# it cannot be taught against the real Ubuntu archive: that needs Internet inside the
# topology, downloads tens of MB per student, and gives a different answer every week, so no
# activity written against it stays correct. A repository the appliance owns is deterministic,
# offline and instant — the same three updates, in the same three suites, on every student's
# machine, this term and next.
#
# Derived from cqugns3/ubuntunode so a console on it behaves like every other Ubuntu node, and
# because it already ships the two things this needs: nginx to serve the repository and
# dpkg-deb to build it. Nothing is added to the image but the repository itself.
#
# The same node also serves a few REAL Ubuntu packages, in a fourth suite, cqu-packages, so that a
# lab can install a service from code offline. They are here, and not in ubuntunode, so that each
# node keeps to one job. See gns3-dev/notes/package-server.md.
FROM cqugns3/ubuntunode

# Build the repository INTO the image. Three suites (cqu-base, cqu-security, cqu-updates) with six
# made-up packages, and cqu-packages with the real ones downloaded here; proper dists/ indices — the generator's docstring explains the shape and why.
#
# /opt is deliberately NOT one of ubuntunode's GNS3 volumes (/etc, /root, /home, /var/www,
# /usr/local/bin). That is the point: the repository is part of the image, so a student cannot
# leave it in a broken state and every project starts from the same bytes. Serving it out of
# /var/www would have put it in a volume, where a half-finished experiment persists.
#
# --download-only fetches a package and whatever ubuntunode lacks of its dependencies. nginx is
# already in ubuntunode, hence --reinstall: a lab removes it and has to be able to put it back.
# To add a package, add its name to the first install line. All in one RUN, so the downloads do
# not stay in a layer.
COPY build-repo.py /usr/local/sbin/build-repo.py
RUN apt-get update \
 && apt-get install -y --no-install-recommends --download-only bind9 python3-apt \
 && apt-get install -y --reinstall --download-only nginx nginx-common \
 && mkdir -p /tmp/debs && cp /var/cache/apt/archives/*.deb /tmp/debs/ \
 && python3 /usr/local/sbin/build-repo.py \
 && rm -rf /tmp/debs /var/lib/apt/lists/* && apt-get clean

# The start script lives in /usr/local/bin, which IS a volume and is ahead of /bin in PATH, so
# a staff edit on a live node survives a project close — the convention ipv6node's Dockerfile
# records.
COPY start-patchrepo.sh /usr/local/bin/start-patchrepo.sh
RUN chmod +x /usr/local/bin/start-patchrepo.sh

# Fail the build rather than ship a repository that is missing a suite. A patch activity whose
# package source is silently empty wastes a tutorial before anyone works out why.
RUN test -f /opt/cqu-repo/dists/cqu-base/Release \
 && test -f /opt/cqu-repo/dists/cqu-security/Release \
 && test -f /opt/cqu-repo/dists/cqu-updates/Release \
 && test "$(ls /opt/cqu-repo/pool/main/*.deb | wc -l)" = "6" \
 && for p in bind9 nginx nginx-common python3-apt; do \
        grep -qx "Package: $p" /opt/cqu-repo/dists/cqu-packages/main/binary-*/Packages || exit 1; \
    done
