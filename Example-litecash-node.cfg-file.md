`################################################################################
# General options:
################################################################################

# port to start server on
port=10000

# log level [info|debug|verbose]
# log_level=debug

# file log level [info|debug|verbose]
# file_log_level=debug

# old logs cleanup period (days)
# log_cleanup_days=5

################################################################################
# Node options:
################################################################################

# node storage path
# storage=node.db

# directory for compressed history
# history_dir=

# temp directory for compressed history, must be on the same volume
# temp_dir=

# number of mining threads(there is no mining if 0)
 mining_threads=8

 verification_threads=8

# nodes to connect to
 peer=explorer.lite-cash.com:10000
 peer=ca1.lite-cash.com:10000

# port to start stratum server on (pick whatever port you want as long as it doesn't compete with something else)
 stratum_port=11001

# path to stratum server api keys file, and tls certificate and private key
 stratum_secrets_path=.

# Specify the blockchain height to import. The compressed history is asumed to be downloaded the the specified directory
# import=0

# Enforce re-synchronization (soft reset)
# resync=0

# Owner viewer key
owner_key=<owner key here>

# Standalone miner key
miner_key=<miner key here>

# password for keys
pass=<password here>`