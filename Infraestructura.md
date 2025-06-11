<div class="markdown-body">

<h1>Documentación del Proyecto</h1>

<h2>1. Infraestructura</h2>

<h3>1.1 Máquina Virtual en Azure</h3>

<ul>
  <li><strong>Región</strong>: East US</li>
  <li><strong>Tipo de instancia</strong>: Standard B2s (2 vCPUs, 4 GB RAM)</li>
  <li><strong>Sistema Operativo</strong>: Ubuntu 22.04 LTS</li>
  <li><strong>Configuración automática</strong>:
    <ul>
      <li>La aplicación se inicia automáticamente al reiniciar la VM gracias a PM2 (<code>pm2 startup</code> + <code>pm2 save</code>)</li>
      <li>Puerto expuesto: 80 (HTTP)</li>
    </ul>
  </li>
</ul>

<p><strong>Captura de la VM en Azure</strong>:</p>
<p><img src="https://github.com/JoseGuerrero16/Gesti-n-de-inventario/blob/main/VM-azure.png" alt="Captura de VM Azure"></p>

<h2>2. Pipeline CI/CD con GitHub Actions</h2>

<h3>2.1 Archivo de Workflow</h3>

<ul>
  <li><strong>Ruta</strong>: <code>.github/workflows/deploy.yml</code></li>
  <li><strong>Trigger</strong>: Se ejecuta en cada <code>push</code> o <code>merge</code> a la rama <code>master</code></li>
</ul>

<p>Ver archivo completo: <a href="https://github.com/inf-331-grupo-9/proyecto/blob/master/.github/workflows/deploy.yml">deploy.yml</a></p>

<h3>2.2 Secrets Utilizados</h3>

<table>
  <thead>
    <tr>
      <th>Secret</th>
      <th>Descripción</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>SSH_PRIVATE_KEY</code></td>
      <td>Clave SSH para acceder a la VM</td>
    </tr>
    <tr>
      <td><code>VM_PUBLIC_IP</code></td>
      <td>IP pública de la VM en Azure</td>
    </tr>
    <tr>
      <td><code>SLACK_WEBHOOK_URL</code></td>
      <td>Webhook de Slack para notificaciones</td>
    </tr>
  </tbody>
</table>

<h3>2.3 Pasos del Pipeline</h3>

<ol>
  <li><strong>Checkout del código</strong>: Descarga el repositorio</li>
  <li><strong>Conexión SSH</strong>: Accede a la VM usando la clave privada</li>
  <li><strong>Despliegue</strong>:
    <ul>
      <li>Respalda el archivo <code>.env</code> (si existe)</li>
      <li>Actualiza el código (<code>git pull</code>)</li>
      <li>Reinstala dependencias (<code>npm install</code>)</li>
      <li>Reinicia los servicios con PM2 (tanto backend como frontend)</li>
    </ul>
  </li>
</ol>

<p><strong>Captura del workflow en GitHub Actions</strong>:</p>
<p><img src="https://github.com/inf-331-grupo-9/proyecto/blob/master/Workflows.png" alt="Captura de Workflow"></p>

<h2>3. Notificaciones en Slack</h2>

<h3>Configuración</h3>

<ul>
  <li>Webhook creado en Slack en el canal <code>#notificaciones-despliegue</code></li>
</ul>

<h3>Mensajes de ejemplo</h3>

<h4>✅ Éxito</h4>
<pre><code>:white_check_mark: *Despliegue exitoso* del proyecto `grupo9-proyecto` en commit `a1b2c3d` por `usuario`</code></pre>

<h4>❌ Error</h4>
<pre><code>:x: *Falló el despliegue* del proyecto `grupo9-proyecto`. Ver logs: [Enlace_al_log_de_GitHub_Actions]</code></pre>

<p><strong>Captura de notificación en Slack</strong>:</p>
<p><img src="https://github.com/inf-331-grupo-9/proyecto/blob/master/NotificacionesSlack.png" alt="Captura de Slack"></p>

<h2>4. Solución de Problemas</h2>

<h3>4.1 Errores</h3>

<h4>"Permission denied (publickey)"</h4>

<ul>
  <li><strong>Causa</strong>: La clave SSH no está correctamente configurada</li>
  <li><strong>Solución</strong>:
    <pre><code># Verificar formato de la clave:
ssh-keygen -p -f ~/.ssh/tu_key</code></pre>
  </li>
</ul>

<h4>PM2 no persiste tras reinicio</h4>

<ul>
  <li><strong>Solución</strong>:
    <pre><code>pm2 startup
pm2 save</code></pre>
  </li>
</ul>

<h3>4.2 Logs Importantes</h3>

<ul>
  <li><strong>Backend</strong>:
    <pre><code>cat /home/azureuser/.pm2/logs/backend-error.log</code></pre>
  </li>
  <li><strong>Frontend</strong>:
    <pre><code>cat /home/azureuser/.pm2/logs/frontend-error.log</code></pre>
  </li>
</ul>
[Video informativo cambios e implementaciones](https://youtu.be/X-h3oqw0Wqs)
</div>

