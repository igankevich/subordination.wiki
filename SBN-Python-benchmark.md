```bash
#!/bin/sh
# Run from subordination project! 
 
set -e
 
pull=0 # on/off guix pull
base_dir=/var/tmp/dima12101/sbn
sbn_profile=$base_dir/sbn
guix_profile=$base_dir/guix
all_nodes="g1
g2
g3
g4
g5
g6"
max_nodes=6
 
get_nodes() {
    head -n "$1" <<< "$all_nodes"
}
 
check_all() {
    # Access to all exe files
    for i in $all_nodes
    do
        echo -n $i
        ssh dima12101@$i \
            'GUIX_PROFILE='$sbn_profile'
             . $GUIX_PROFILE/etc/profile
             realpath $(which sbnd)'
    done
}
 
build_all() {
    root="/home/dima12101/subordination"
    rsync -acv --exclude=.git --exclude=build --exclude='*~' --delete $PWD/ dima12101@g1:$root/
    
    # Installing dependencies and building the project
    for i in $all_nodes
    do
        ssh dima12101@$i \
            "set -ex
             if test $pull = 1 || ! test -e $guix_profile/bin/guix
             then
                 mkdir -p $base_dir
                 guix pull --channels=$root/guix/channels.scm --profile=$guix_profile
             fi
             sed 's/@name@/subordination/g;s/@version@/0.0.0/g;s|@source_root@|$root|g' < $root/guix/package.scm.in > /tmp/sbn.scm
             mkdir -p $base_dir
             $guix_profile/bin/guix package -f /tmp/sbn.scm -i openmpi tcpdump --profile=$sbn_profile --substitute-urls='http://g1:55555 https://guix.cmmshq.ru'" &
        test "$i" = "g1" && wait
    done
    wait
    check_all
}
 
spec_data_path="$PWD/../data"
 
spec_data() {
    root="$base_dir/subordination-data"
    for i in $all_nodes
    do
    	ssh -n dima12101@$i "mkdir -p $root"
    	rsync -acv --exclude=.git --delete $spec_data_path/ dima12101@$i:$root/
    done
}
 
sbnd_kill() {
    i="$1"
    echo "Kill sbnd on $i"
    set +e
    ssh -n dima12101@$i 'pkill -9 sbnd; pkill -9 sbnc; pkill -9 spec;  pkill -9 sbn-python3'
    set -e
}
 
simulate_power_failure() {
    i="$1"
    spec_suffix="$2"
    echo "Kill sbnd,sbnc,spec,sbn-python3 on $i"
    set +e
    ssh -n dima12101@$i.cmms '
pkill -9 sbnd;
pkill -9 sbnc;
pkill -9 spec;
pkill -9 sbn-python3; 
cp '$base_dir'/sbnd.log /tmp/spec-'$spec_suffix'/sbnd-$(hostname).log.old
'
    set -e
}
 
 
spec_benchmark() {
    spec_suffix="$1" # sbn or not
    failure="$2"
    if test -z "$failure"
    then
        failure="unused"
    fi
    failure_suffix="$3"
    failure_node=""
    
    out_base_dir=benchmarks/spec-$spec_suffix$failure_suffix
    mkdir -p $out_base_dir
 
    for n in $(seq 1 6)
    do
        for iter in $(seq 1 3)
        do
            # Kill all processes on each node
            for i in $(get_nodes "$max_nodes")
            do
                sbnd_kill $i
            done
 
            # Running sbnd on each node
            nodes=$(get_nodes "$n")
            for i in $nodes
            do
                echo "Start sbnd on $i"
		        ssh -n dima12101@$i \
                    'GUIX_PROFILE='$sbn_profile'
                    . $GUIX_PROFILE/etc/profile
                    rm -f '$base_dir'/transactions '$base_dir'/10.2.* '$base_dir'/sbnd.log
                    cat > sbnd.properties << EOF
#remote.min-input-buffer-size=1703936
#remote.min-output-buffer-size=1703936
#process.min-input-buffer-size=13631488
#process.min-output-buffer-size=13631488
#unix.min-input-buffer-size=65536
#unix.min-output-buffer-size=65536
discoverer.fanout=99999
network.allowed-interface-addresses=10.2.0.0/24
process.allow-root=1
remote.connection-timeout=7s
remote.max-connection-attempts=1
discoverer.scan-interval=30s
network.interface-update-interval=1h
transactions.directory='$base_dir'
discoverer.profile=0
discoverer.max-attempts=10
discoverer.cache-directory='$base_dir' 
EOF
                    nohup sbnd config=sbnd.properties < /dev/null > '$base_dir'/sbnd.log 2>&1 &
                    '
            done
            sleep 1
	    
            	    
            # Creating a folder for results on each node
            for i in $nodes
            do
                ssh -n dima12101@$i 'mkdir -p /tmp/spec-'$spec_suffix'; rm -rf /tmp/spec-'$spec_suffix'/*'
            done
            
            if test "$spec_suffix" = "sbn"
            then
                echo "sbn"
                sbnc_spec='spec'
            else
                echo "python"
		        sbnc_spec='sbn-python3 /home/dima12101/subordination/src/examples/python/spec.py'
	        fi
	    
	        spec_input="$base_dir/subordination-data/2017"
	        #spec_input=''$base_dir'/subordination-data/2017/41013/ '$base_dir'/subordination-data/2017/42001/ '$base_dir'/subordination-data/2017/42002/' 
	      
            if test "$n" = "1"
            then
                first_node=$(get_nodes 1)
            else
                first_node=$(get_nodes 2 | tail -n 1)
            fi
 
            case "$failure" in
                SBN_TEST_SUBORDINATE_FAILURE)
                    if test "$n" = "1"
                    then
                        failure_node=""
                    elif test "$n" = "2"
                    then
                        failure_node="$first_node"
                    else
                        failure_node=$(get_nodes $n | tail -n 1)
                    fi
                    ;;
                SBN_TEST_SUPERIOR_FAILURE)
                    failure_node="$first_node"
                    ;;
                SBN_TEST_SUPERIOR_COPY_FAILURE)
                    if test "$n" = "1"
                    then
                        failure_node=""
                    elif test "$n" = "2"
                    then
                        failure_node=$(get_nodes 1)
                    else
                        failure_node=$(get_nodes $n | tail -n 1)
                    fi
                    ;;
                SBN_TEST_POWER_FAILURE)
                    failure_node=none
                    ;;
                unused)
                    true
                    ;;
                *)
                    echo "Unknown failure type: $failure"
                    false
                    ;;
            esac
 
            if test "$failure" = "SBN_TEST_SUBORDINATE_FAILURE" && test "$n" = "2"
            then
                set +e
            fi
            if test "$failure" = "SBN_TEST_SUPERIOR_FAILURE"
            then
                set +e
            fi
            ssh dima12101@$first_node '
                GUIX_PROFILE='$sbn_profile'
                . $GUIX_PROFILE/etc/profile
                sbnc select -t node -o rec
                cd /tmp/spec-'$spec_suffix'
                cat > /home/dima12101/sbnc.properties << EOF
local.num-upstream-threads=1
local.num-downstream-threads=0
#remote.min-input-buffer-size=8388608
#remote.min-output-buffer-size=8388608
EOF
                export SBN_CONFIG=/home/dima12101/sbnc.properties
                export '$failure'='$failure_node'
                export SBN_TEST_SLEEP_FOR=10
                echo "Failure: '$failure'"
                echo "Failing node: '$failure_node'"
                echo "Superior node: '$first_node'"
                echo "Superior copy node: '$(get_nodes 1)'"
                sbnc '$sbnc_spec' '$spec_input'
                ' &
 
            if test "$failure" = "SBN_TEST_POWER_FAILURE"
            then
                sleep 10
                /gnu/store/nza57c2z08vl8q398xrn230i0rwj4qf9-espeak-ng-1.49.2/bin/espeak 'Power off' &
                for i in $nodes
                do
                    simulate_power_failure $i $spec_suffix &
                done
                wait
                for i in $nodes
                do
                    echo "Start sbnd with transactions on $i"
                    ssh -n dima12101@$i \
                        'GUIX_PROFILE='$sbn_profile'
                        . $GUIX_PROFILE/etc/profile
                        cat > sbnd.properties << EOF
#remote.min-input-buffer-size=1703936
#remote.min-output-buffer-size=1703936
#process.min-input-buffer-size=13631488
#process.min-output-buffer-size=13631488
#unix.min-input-buffer-size=65536
#unix.min-output-buffer-size=65536
discoverer.fanout=99999
network.allowed-interface-addresses=10.2.0.0/24
process.allow-root=1
remote.connection-timeout=7s
remote.max-connection-attempts=1
discoverer.scan-interval=30s
network.interface-update-interval=1h
transactions.directory='$base_dir'
discoverer.profile=0
discoverer.max-attempts=10
discoverer.cache-directory='$base_dir'
transactions.recover-after=20s
EOF
                        nohup sbnd config=sbnd.properties < /dev/null > '$base_dir'/sbnd.log 2>&1 &
                        '
                done
                echo "Press ENTER to continue"
                read answer
            else
                wait
            fi
 
            if test "$failure" = "SBN_TEST_SUBORDINATE_FAILURE" && test "$n" = "2"
            then
                set -e
                echo "Press ENTER to continue"
                read answer
            fi
            if test "$failure" = "SBN_TEST_SUPERIOR_FAILURE"
            then
                set -e
                echo "Press ENTER to continue"
                read answer
            fi
 
            # Kill all processes on each node
            for i in $nodes
            do
                sbnd_kill $i &
            done
            wait
 
            # Uploading results
            output_dir=$out_base_dir/$n/$iter
            mkdir -p $output_dir
            echo "rsync"
            for i in $nodes
            do
                ssh -n dima12101@$i 'cp '$base_dir'/sbnd.log /tmp/spec-'$spec_suffix'/sbnd-'$(hostname)'.log'
                rsync -a dima12101@$i:/tmp/spec-$spec_suffix/ $output_dir/
            done
        done
 
        # Visualize
        #spec_collect $spec_suffix $failure_suffix
    done
}
 
spec_collect() {
    suffix=$1
    failure_suffix=$2
    out_base_dir=benchmark/spec-$suffix$failure_suffix
    
    out_file='benchmarks/spec-'$suffix''$failure_suffix'.log'
    # Collect files with logs to one
    {
        echo "num-nodes time"
 
        for j in $out_base_dir/*
        do
            if ! test -d "$j"
            then
                continue
            fi
            num_nodes=$(basename $j)
           
 
            time_nodes=0
            number_iters=0
            for i in $j/*
            do   
                if test -f $i/time2.log
                then
                    time_iter=$(cat $i/time2.log)
                else
                    time_iter=$(cat $i/time.log)
                fi
                time_nodes=$(expr $time_nodes + $time_iter)
                number_iters=$(expr $number_iters + 1)
            done
            time_nodes=$(expr $time_nodes / $number_iters)
            echo -ne "$num_nodes $time_nodes \n"
        done
    } > $out_file
    
    sort -nk1 -o $out_file $out_file
    break 
    
    # Tables are generated
    {
        head -n1 $out_file
        echo "Spec $suffix"
        tail +2 $out_file
    } | column -t -R 1,2,3,4,5,6
    
    out_img='benchmarks/spec-'$suffix'.svg'
    out_title='spec-'$suffix''
    
    # Visualize
    gnuplot -d << EOF
set key autotitle columnheader Left reverse
set terminal svg dynamic size 1920,1080 font 'Liberation Sans, 20' lw 2
set output '$out_img'
#set multiplot layout 3,2
set xlabel 'No. of nodes'
#set xrange [0:*]
set ylabel 'Time, s'
set yrange [0:*]
#set xtics nomirror out 1,8 add ('2' 2, '3' 3, '4' 4, '5' 5, '6' 6)
#set xtics nomirror out 4,4 add ('2' 2, '3' 3)
set ytics nomirror out
set grid
set border 1+2
plot 'benchmarks/spec-$suffix.log' using 1:(\$2*1e-6) with points ps 2 pt 1 lw 2 title 'spec-$suffix', \
     'benchmarks/spec-$suffix-subordinate.log' using 1:(\$2*1e-6) with points ps 2 pt 2 lw 2 title 'spec-$suffix (subordinate failure)', \
     'benchmarks/spec-$suffix-superior.log' using 1:(\$2*1e-6) with points ps 2 pt 4 lw 2 title 'spec-$suffix (superior failure)', \
     'benchmarks/spec-$suffix-superior-copy.log' using 1:(\$2*1e-6) with points ps 2 pt 3 lw 2 title 'spec-$suffix (superior copy failure)', \
     'benchmarks/spec-$suffix-power.log' using 1:(\$2*1e-6) with points ps 2 pt 6 lw 2 title 'spec-$suffix (power failure)'
EOF
}
 
# Pipeline
#build_all
#spec_data
#spec_benchmark sbn
#spec_benchmark python
#spec_collect python
 
#spec_benchmark python SBN_TEST_SUBORDINATE_FAILURE -subordinate
#spec_benchmark python SBN_TEST_SUPERIOR_FAILURE -superior
#spec_benchmark python SBN_TEST_SUPERIOR_COPY_FAILURE -superior-copy
spec_benchmark python SBN_TEST_POWER_FAILURE -power
 
spec_collect python -power 
```