The goal of this step is to build a set of containers on the ``R5.0`` branch of
Tungsten Fabric, with https://review.opencontrail.org/47586/ applied.

Create a ``~/patches`` directory and copy the ``fix-container-build.patch``
file from the ``build/patches/`` path of the extracted package into it::

    mkdir -p ~/patches
    cp ~/netronome-agilio-vrouter-5.0-tp1/build/patches/* ~/patches

Follow the procedure as described in
https://github.com/Juniper/contrail-dev-env/blob/R5.0/README.md until before
step 3.

After changing to the ``~/contrail-dev-env/`` directory, execute the following
commands::

    git checkout origin/R5.0 -b R5.0
    patch -p1 < ~/patches/fix-container-build.patch
    sudo ./startup.sh -t R5.0

Instead of step 4, execute the following commands::

    docker attach contrail-developer-sandbox
    mkdir -p ~/patches
    curl 'https://review.opencontrail.org/changes/47586/revisions/69b7cfe2721ea6093d9c354094c1dcff7cd9c3bf/patch?download' | base64 -d > ~/patches/controller-fix_vnic_semantics.patch
    cd /root/contrail
    repo sync -j $(nproc)
    cd /root/contrail/controller
    git config --global user.email "your@email.com"
    git config --global user.name "Your Name"
    git am ~/patches/controller-fix_vnic_semantics.patch

At this point, the rest of the guide can be followed, for example to build the
containers required for the deployment, execute::

    cd /root/contrail-dev-env
    make setup
    make dep
    make rpm
    make containers