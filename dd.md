package com.mytest.batch;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class tfcpMain {

	private final Logger logger = LoggerFactory.getLogger(tfcpMain.class);

	public static void main(String[] args) {

		//Set this before the logger start.
		System.setProperty("USER_HOME", "c:/logtest");
		System.setProperty("log.name", "zhang");



		tfcpMain obj = new tfcpMain();
		obj.start();

	}

	private void start() {
		MarcoPoloBean poloBean = new MarcoPoloBean();
		poloBean.sayMarco();
        logger.debug("------ Starting Ant------");
        System.out.println("test");
     	//...
	}
}

<?xml version="1.0" encoding="UTF-8"?>
<configuration>


	<!--<property name="USER_HOME" value="c:/logtest" />-->
	<timestamp key="byDay" datePattern="yyyyMMdd" />
	<appender name="FILE" class="ch.qos.logback.core.FileAppender">
		<file>${USER_HOME}/${log.name}-${byDay}.log</file>
		<encoder>
			<pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{35} - %msg%n</pattern>
		</encoder>
	</appender>
    <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
        <!-- encoders are assigned the type ch.qos.logback.classic.encoder.PatternLayoutEncoder
            by default -->
        <encoder>
            <pattern>%d{HH:mm:ss.SSS} [%thread] %-5level %logger{35} - %msg%n
            </pattern>
        </encoder>
    </appender>

    <root level="debug">
        <appender-ref ref="STDOUT" />
        <appender-ref ref="FILE" />
    </root>
</configuration>
package com.mytest.batch;

import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

public class MarcoPoloBean {

	private static final Logger logger = LoggerFactory.getLogger(MarcoPoloBean.class);

	public void sayMarco() {

		logger.debug("Debugging message");

	}

}

