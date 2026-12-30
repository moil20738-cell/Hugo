# Hugoname: Fabriquer APK
on: [push, workflow_dispatch]
permissions:
  contents: write
jobs:
  apk:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/setup-gradle@v4
        with: { gradle-version: '8.9' }
      - name: Créer le projet
        run: |
          mkdir -p app/src/main/java/app/tirage
          cat > settings.gradle <<'EOF'
          pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
          dependencyResolutionManagement { repositories { google(); mavenCentral() } }
          include ':app'
          EOF
          cat > app/build.gradle <<'EOF'
          plugins { id 'com.android.application' version '8.7.3' }
          android {
              namespace 'app.tirage'
              compileSdk 35
              defaultConfig { applicationId 'app.tirage'; minSdk 28; targetSdk 34; versionCode 1; versionName '1.0' }
          }
          EOF
          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <application android:label="Tirage d'images" android:icon="@android:drawable/ic_menu_gallery"
                android:theme="@android:style/Theme.Material.NoActionBar">
              <activity android:name=".MainActivity" android:exported="true"
                  android:configChanges="orientation|screenSize|keyboardHidden">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
          cat > app/src/main/java/app/tirage/MainActivity.java <<'EOF'
          package app.tirage;

          import android.app.Activity;
          import android.content.Intent;
          import android.database.Cursor;
          import android.graphics.Bitmap;
          import android.graphics.ImageDecoder;
          import android.net.Uri;
          import android.os.Bundle;
          import android.provider.DocumentsContract;
          import android.provider.DocumentsContract.Document;
          import android.widget.*;
          import java.util.*;
          import java.util.concurrent.*;

          public class MainActivity extends Activity {
              private final ExecutorService fond = Executors.newSingleThreadExecutor();
              private final Random hasard = new Random();
              private List<Uri> images = new ArrayList<>();
              private Uri courante, suivanteUri;
              private Bitmap suivante;
              private boolean demande;
              private int version;
              private ImageView vue;
              private TextView info;

              @Override protected void onCreate(Bundle etat) {
                  super.onCreate(etat);
                  LinearLayout page = new LinearLayout(this);
                  page.setOrientation(LinearLayout.VERTICAL);
                  page.setPadding(24, 24, 24, 24);
                  info = new TextView(this);
                  vue = new ImageView(this);
                  vue.setOnClickListener(v -> tirer());
                  page.addView(bouton("Ajouter un dossier", () ->
                      startActivityForResult(new Intent(Intent.ACTION_OPEN_DOCUMENT_TREE), 1)));
                  page.addView(bouton("Retirer tous les dossiers", () -> {
                      for (android.content.UriPermission p : getContentResolver().getPersistedUriPermissions())
                          getContentResolver().releasePersistableUriPermission(p.getUri(), Intent.FLAG_GRANT_READ_URI_PERMISSION);
                      charger();
                  }));
                  page.addView(info);
                  page.addView(vue, new LinearLayout.LayoutParams(-1, 0, 1));
                  Button tirer = bouton("TIRER", this::tirer);
                  tirer.setTextSize(24);
                  page.addView(tirer, new LinearLayout.LayoutParams(-1, 220));
                  setContentView(page);
                  charger();
              }

              private Button bouton(String texte, Runnable action) {
                  Button b = new Button(this);
                  b.setText(texte);
                  b.setOnClickListener(v -> action.run());
                  return b;
              }

              @Override protected void onActivityResult(int code, int resultat, Intent data) {
                  if (resultat != RESULT_OK || data == null) return;
                  getContentResolver().takePersistableUriPermission(data.getData(), Intent.FLAG_GRANT_READ_URI_PERMISSION);
                  charger();
              }

              private void charger() {
                  int v = ++version;
                  images = new ArrayList<>();
                  suivante = null;
                  courante = null;
                  demande = false;
                  vue.setImageDrawable(null);
                  info.setText("Lecture des dossiers…");
                  fond.execute(() -> {
                      Set<Uri> trouvees = new LinkedHashSet<>();
                      for (android.content.UriPermission p : getContentResolver().getPersistedUriPermissions())
                          lire(p.getUri(), DocumentsContract.getTreeDocumentId(p.getUri()), trouvees);
                      runOnUiThread(() -> {
                          if (v != version) return;
                          images = new ArrayList<>(trouvees);
                          info.setText(images.size() + " image(s)");
                          preparer();
                      });
                  });
              }

              private void lire(Uri arbre, String id, Set<Uri> sortie) {
                  Uri enfants = DocumentsContract.buildChildDocumentsUriUsingTree(arbre, id);
                  String[] colonnes = { Document.COLUMN_DOCUMENT_ID, Document.COLUMN_MIME_TYPE };
                  try (Cursor c = getContentResolver().query(enfants, colonnes, null, null, null)) {
                      while (c != null && c.moveToNext()) {
                          String doc = c.getString(0), type = c.getString(1);
                          if (Document.MIME_TYPE_DIR.equals(type)) lire(arbre, doc, sortie);
                          else if (type != null && type.startsWith("image/"))
                              sortie.add(DocumentsContract.buildDocumentUriUsingTree(arbre, doc));
                      }
                  } catch (Exception e) { /* dossier supprimé ou inaccessible */ }
              }

              // L'image suivante est chargée à l'avance : affichage immédiat
              private void preparer() {
                  if (images.isEmpty()) return;
                  Uri choix;
                  do { choix = images.get(hasard.nextInt(images.size())); }
                  while (images.size() > 1 && choix.equals(courante));
                  Uri uri = choix;
                  int v = version;
                  fond.execute(() -> {
                      Bitmap image = null;
                      try {
                          image = ImageDecoder.decodeBitmap(ImageDecoder.createSource(getContentResolver(), uri), (d, i, s) -> {
                              int grand = Math.max(i.getSize().getWidth(), i.getSize().getHeight());
                              d.setTargetSampleSize(Math.max(1, grand / 2000));
                          });
                      } catch (Exception e) { /* image illisible */ }
                      Bitmap prete = image;
                      runOnUiThread(() -> {
                          if (v != version) return;
                          if (prete == null) { images.remove(uri); preparer(); return; }
                          suivante = prete;
                          suivanteUri = uri;
                          if (demande) tirer();
                      });
                  });
              }

              private void tirer() {
                  if (suivante == null) { demande = !images.isEmpty(); return; }
                  demande = false;
                  vue.setImageBitmap(suivante);
                  courante = suivanteUri;
                  suivante = null;
                  preparer();
              }
          }
          EOF
      - run: gradle :app:assembleDebug
      - uses: actions/upload-artifact@v4
        with: { name: TirageImages, path: app/build/outputs/apk/debug/app-debug.apk }
      - name: Publier APK
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh release create "v${{ github.run_number }}" app/build/outputs/apk/debug/app-debug.apk --repo "${{ github.repository }}" --title "Tirage d'images" --notes "Touche app-debug.apk pour le télécharger."
