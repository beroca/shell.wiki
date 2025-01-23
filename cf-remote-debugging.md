
cf ssh-enabled ${appName}

cf enable-ssh ${appName}

cf set-env ${appName} JBP_CONFIG_DEBUG '{enabled: true}'

cf env ${appName}

JAVA_TOOL_OPTIONS: -Xms1g -Xmx2g -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=8000
JBP_CONFIG_DEBUG: {enabled: true}

cf restage ${appName}

cf ssh ${appName} -N -T -L 8000:localhost:8000

