Configuração do realm de autenticação:

<security-domains>
                <security-domain name="realm_login" cache-type="default">
                    <authentication>
                        <login-module code="Database" flag="required">
                            <module-option name="dsJndiName" value="java:/LoginJSFRealmDS"/>
                            <module-option name="principalsQuery" value="SELECT U.DSSENHA FROM USUARIO U WHERE U.DSUSUARIO = ?"/>
                            <module-option name="rolesQuery" value="SELECT G.DSGRUPO, 'Roles' FROM USUARIO U, USUARIOGRUPO UG, GRUPO G WHERE UG.IDGRUPO = G.IDGRUPO AND UG.IDUSUARIO = U.IDUSUARIO AND U.DSUSUARIO = ?"/>
                            <module-option name="hashAlgorithm" value="MD5"/>
                            <module-option name="hashEncoding" value="hex"/>
                        </login-module>
                    </authentication>
                </security-domain>
                <security-domain name="jboss-web-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
                <security-domain name="jboss-ejb-policy" cache-type="default">
                    <authorization>
                        <policy-module code="Delegating" flag="required"/>
                    </authorization>
                </security-domain>
            </security-domains>