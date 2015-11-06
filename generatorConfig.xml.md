    <context id="oracle" targetRuntime="MyBatis3">
    	
    	<plugin type="org.mybatis.generator.plugins.LazybonesPlugin">
    		<property name="commentOut" value="true"/>
    	</plugin>
    	
    	<commentGenerator type="org.mybatis.generator.plugins.LazybonesCommentGenerator">
    		<property name="suppressDate" value="true" />
    	</commentGenerator>
    </context>