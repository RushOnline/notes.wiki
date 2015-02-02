# Tuxguitar @ Jack1

    TARGET="/mnt/opt/builder"
    debootstrap --include=aptitude,tasksel,dselect,nano,wget trusty $TARGET http://ppa.natm.ru/ubuntu
    for MP in dev proc sys; do mount -o bind /$MP $TARGET/$MP; done
    env debian_chroot=builder chroot $TARGET
    export RUNLEVEL=1

    cat > /etc/apt/sources.list <<EOF
    # Description: https://help.ubuntu.com/community/UbuntuUpdates
    
    deb http://ppa.natm.ru/ubuntu `lsb_release -sc`          main restricted universe multiverse
    deb-src http://ppa.natm.ru/ubuntu `lsb_release -sc`          main restricted universe multiverse
    deb http://ppa.natm.ru/ubuntu `lsb_release -sc`-security main restricted universe multiverse
    deb-src http://ppa.natm.ru/ubuntu `lsb_release -sc`-security main restricted universe multiverse
    
    # recommended updates
    deb http://ppa.natm.ru/ubuntu `lsb_release -sc`-updates   main restricted universe multiverse
    deb-src http://ppa.natm.ru/ubuntu `lsb_release -sc`-updates   main restricted universe multiverse
    
    # may be dangerous updates (after testing moved to updates/security)
    # deb http://ppa.natm.ru/ubuntu `lsb_release -sc`-proposed  main restricted universe multiverse
    
    # enable only if you need it really
    # deb http://ppa.natm.ru/ubuntu `lsb_release -sc`-backports main restricted universe multiverse
    EOF
    
    useradd -m -s `which bash` rush

    apt-get update
    apt-get build-dep tuxguitar
    apt-get install devscripts vim-nox mc
    
    su - rush

Search fresh [tuxguitar source](http://packages.ubuntu.com/tuxguitar), download it with `dget -xu`

    dget -xu http://archive.ubuntu.com/ubuntu/pool/universe/t/tuxguitar/tuxguitar_1.2-20.dsc
    cd tuxguitar-1.2
    vi debian/control

Change `Package: tuxguitar-jack Depends` entry to:

    Depends: ${misc:Depends}, tuxguitar (= ${source:Version}), libjack0 | libjack-jackd2-0

Add libjack-jackd2-dev | libjack-dev to Build-Depends.

    dch -i
      * Backport to 14.04
      * Use libjack0 or libjack-jackd2-0 as tuxguitar-jack dependencies
    fakeroot make -f debian/rules binary

Ready!