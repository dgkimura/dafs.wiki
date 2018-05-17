Welcome to the dafs wiki!

Below script is a way to start multiple servers on a single machine.

```bash
#!/bin/bash
#
# $ sh setup.sh 1
# $ sh setup.sh 2
# $ sh setup.sh 3

NODE_NUMBER=$1
IDENTITY="$((10000000+${1}))-0000-0000-0000-000000000000"

mkdir -p node-${NODE_NUMBER}
pushd node-${NODE_NUMBER}

# XXX: Assume max nodes is 50...
echo "port = $(((${NODE_NUMBER-1})*4+7050))"
echo "port = $(((${NODE_NUMBER-1})*4+8050))"
echo "port = $(((${NODE_NUMBER-1})*4+9050))"
echo "identity=${IDENTITY}" 

echo "[node]" > config.ini
echo "[partition-minus]" >> config.ini
echo "port = $(((${NODE_NUMBER-1})*4+7050))" >> config.ini
echo "ping-interval-in-seconds = 1" >> config.ini
echo "[partition-zero]" >> config.ini
echo "port = $(((${NODE_NUMBER-1})*4+8050))" >> config.ini
echo "ping-interval-in-seconds = 1" >> config.ini
echo "[partition-plus]" >> config.ini
echo "port = $(((${NODE_NUMBER-1})*4+9050))" >> config.ini
echo "ping-interval-in-seconds = 1" >> config.ini
ulimit -c unlimited

# Run
cp ../build/dependencies/paxos/paxos-prefix/src/paxos-build/dependencies/boost/boost-prefix/lib/* .
../build/src/dafs-server --identity=${IDENTITY} --port=$((${NODE_NUMBER}+9000))

# Attach DEBUGGER
#lldb -- ../build/src/dafs-server --identity=${IDENTITY} --port=$((${NODE_NUMBER}+9000))
popd
```