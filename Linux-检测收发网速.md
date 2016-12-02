    while true;
    do
        tx=`cat /sys/class/net/wlan0/statistics/tx_bytes`
        rx=`cat /sys/class/net/wlan0/statistics/rx_bytes`
        sleep 4;
        tx1=`cat /sys/class/net/wlan0/statistics/tx_bytes`
        tx_speed=$(( (tx1-tx)/4*8/1024 ))

        rx1=`cat /sys/class/net/wlan0/statistics/rx_bytes`
        rx_speed=$(( (rx1-rx)/4*8/1024 ))
        echo "tx_speed = $tx_speed kbps, rx_speed = $rx_speed kbps,"
    done