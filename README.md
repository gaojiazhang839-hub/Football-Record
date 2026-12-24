# Football-Record
name: Build Android APK 2.0

on:
  workflow_dispatch:
  push:
    branches: [ main ]
    paths:
      - ".github/workflows/build.yml"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4

      - name: Create Android project
        run: |
          mkdir -p app/src/main/java/com/goalhistory

          cat > settings.gradle <<'EOF'
          pluginManagement {
            repositories {
              google()
              mavenCentral()
              gradlePluginPortal()
            }
          }
          dependencyResolutionManagement {
            repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
            repositories {
              google()
              mavenCentral()
            }
          }
          rootProject.name = "GoalHistory"
          include ':app'
          EOF

          cat > build.gradle <<'EOF'
          plugins {
            id 'com.android.application' version '8.5.2' apply false
          }
          EOF

          cat > app/build.gradle <<'EOF'
          plugins {
            id 'com.android.application'
          }
          android {
            namespace 'com.goalhistory'
            compileSdk 35
            defaultConfig {
              applicationId 'com.goalhistory'
              minSdk 24
              targetSdk 28
              versionCode 2
              versionName '2.0'
            }
          }
          EOF

          cat > app/src/main/AndroidManifest.xml <<'EOF'
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.INTERNET"/>
            <application
              android:label="绝代双骄"
              android:usesCleartextTraffic="false"
              android:theme="@android:style/Theme.Material.NoActionBar">
              <activity
                android:name=".MainActivity"
                android:exported="true">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN"/>
                  <category android:name="android.intent.category.LAUNCHER"/>
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF
                    cat > app/src/main/java/com/goalhistory/MainActivity.java <<'EOF'
          package com.goalhistory;

          import android.app.*;
          import android.os.*;
          import android.graphics.Color;
          import android.view.*;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;
          import android.widget.*;
          import org.json.*;

          public class MainActivity extends Activity {
            String player = "梅西", team = "全部";
            JSONArray data = new JSONArray();
            LinearLayout root, list;
            EditText search;
            Spinner filter;
            WebView web;

            String[] teams() {
              return player.equals("梅西")
                ? new String[]{"全部","阿根廷","巴塞罗那","巴黎圣日耳曼","迈阿密国际"}
                : new String[]{"全部","葡萄牙","葡萄牙体育","曼联","皇家马德里","尤文图斯","利雅得胜利"};
            }

            @Override
            public void onCreate(Bundle b) {
              super.onCreate(b);
              try {
                data = new JSONArray(getPreferences(0).getString("goals", "[]"));
              } catch (Exception e) {
                data = new JSONArray();
              }
              showHome();
            }

            TextView text(String s, int size) {
              TextView t = new TextView(this);
              t.setText(s);
              t.setTextSize(size);
              t.setTextColor(Color.WHITE);
              t.setPadding(12,14,12,14);
              return t;
            }

            Button button(String s, Runnable r) {
              Button b = new Button(this);
              b.setText(s);
              b.setOnClickListener(v -> r.run());
              return b;
            }

            Spinner spinner(String[] values) {
              Spinner s = new Spinner(this);
              s.setAdapter(new ArrayAdapter<String>(
                this, android.R.layout.simple_spinner_dropdown_item, values
              ));
              return s;
            }

            void save() {
              getPreferences(0).edit().putString("goals", data.toString()).apply();
            }

            void showHome() {
              if (web != null) {
                web.stopLoading();
                web.destroy();
                web = null;
              }
              root = new LinearLayout(this);
              root.setOrientation(1);
              root.setPadding(24,35,24,10);
              root.setBackgroundColor(Color.rgb(16,24,40));
              setContentView(root);

              TextView title = text("GOAL HISTORY\n绝代双骄 · 进球档案",25);
              title.setTextColor(Color.rgb(255,204,119));
              root.addView(title);

              LinearLayout tabs = new LinearLayout(this);
              root.addView(tabs);
              tabs.addView(button("梅西", () -> {
                player = "梅西";
                team = "全部";
                showHome();
              }), new LinearLayout.LayoutParams(0,-2,1));
              tabs.addView(button("C罗", () -> {
                player = "C罗";
                team = "全部";
                showHome();
              }), new LinearLayout.LayoutParams(0,-2,1));

              root.addView(button("在线查看梅西进球档案", () ->
                online("https://www.messivsronaldo.info/messi-goal-explorer")));
              root.addView(button("在线查看C罗进球档案", () ->
                online("https://www.messivsronaldo.info/ronaldo-goal-explorer")));

              root.addView(text(player + " · 已收录 " + count() + " 球（本机手动记录）",18));

              filter = spinner(teams());
              root.addView(filter);

              search = new EditText(this);
              search.setSingleLine(true);
              search.setTextColor(Color.WHITE);
              search.setHintTextColor(Color.LTGRAY);
              search.setHint("搜索日期、赛事、对手");
              root.addView(search);

              LinearLayout actions = new LinearLayout(this);
              root.addView(actions);
              actions.addView(button("搜索筛选", () -> {
                team = filter.getSelectedItem().toString();
                refresh();
              }), new LinearLayout.LayoutParams(0,-2,1));
              actions.addView(button("＋ 添加进球", () -> edit(-1)),
                new LinearLayout.LayoutParams(0,-2,1));

              ScrollView scroll = new ScrollView(this);
              root.addView(scroll, new LinearLayout.LayoutParams(-1,0,1));
              list = new LinearLayout(this);
              list.setOrientation(1);
              scroll.addView(list);
              refresh();
            }
                        void online(String url) {
              LinearLayout page = new LinearLayout(this);
              page.setOrientation(1);
              page.setBackgroundColor(Color.rgb(16,24,40));
              page.addView(button("← 返回进球记录", () -> showHome()));
              web = new WebView(this);
              web.getSettings().setJavaScriptEnabled(true);
              web.getSettings().setDomStorageEnabled(true);
              web.setWebViewClient(new WebViewClient());
              page.addView(web, new LinearLayout.LayoutParams(-1,0,1));
              setContentView(page);
              web.loadUrl(url);
            }

            @Override
            public void onBackPressed() {
              if (web != null) {
                if (web.canGoBack()) {
                  web.goBack();
                } else {
                  showHome();
                }
              } else {
                super.onBackPressed();
              }
            }

            int count() {
              int n = 0;
              for (int i = 0; i < data.length(); i++) {
                JSONObject g = data.optJSONObject(i);
                if (g != null && g.optString("p").equals(player)) n++;
              }
              return n;
            }

            void refresh() {
              if (list == null || search == null) return;
              list.removeAllViews();
              String q = search.getText().toString().trim().toLowerCase();
              for (int i = 0; i < data.length(); i++) {
                JSONObject g = data.optJSONObject(i);
                if (g == null || !g.optString("p").equals(player)) continue;
                if (!team.equals("全部") && !g.optString("t").equals(team)) continue;
                if (!g.toString().toLowerCase().contains(q)) continue;
                final int index = i;
                TextView card = text(
                  g.optString("d") + " · " + g.optString("t") +
                  "\n" + g.optString("m") +
                  "\n第 " + g.optString("v") + " 分钟" +
                  "\n" + g.optString("n"),18);
                card.setOnClickListener(v -> edit(index));
                list.addView(card);
              }
            }

            EditText field(LinearLayout form, String hint, String value) {
              EditText e = new EditText(this);
              e.setSingleLine(true);
              e.setTextColor(Color.WHITE);
              e.setHintTextColor(Color.LTGRAY);
              e.setHint(hint);
              e.setText(value);
              form.addView(e);
              return e;
            }

            void edit(int index) {
              JSONObject old = index < 0 ? new JSONObject() : data.optJSONObject(index);
              if (old == null) old = new JSONObject();

              LinearLayout form = new LinearLayout(this);
              form.setOrientation(1);
              form.setPadding(24,0,24,0);

              String[] ts = teams();
              String[] choices = new String[ts.length - 1];
              System.arraycopy(ts,1,choices,0,choices.length);
              Spinner club = spinner(choices);
              form.addView(club);
              for (int i = 0; i < choices.length; i++) {
                if (choices[i].equals(old.optString("t"))) club.setSelection(i);
              }

              EditText date = field(form,"日期 YYYY-MM-DD",old.optString("d"));
              EditText match = field(form,"赛事 / 对手 / 比分",old.optString("m"));
              EditText minute = field(form,"进球分钟",old.optString("v"));
              EditText note = field(form,"备注 / 进球方式",old.optString("n"));
                            AlertDialog dialog = new AlertDialog.Builder(this)
                .setTitle(index < 0 ? "添加进球" : "修改进球")
                .setView(form)
                .setPositiveButton("保存",null)
                .setNegativeButton("取消",null)
                .setNeutralButton("删除",null)
                .create();

              dialog.setOnShowListener(v -> {
                dialog.getButton(-3).setVisibility(index < 0 ? View.GONE : View.VISIBLE);
                dialog.getButton(-3).setOnClickListener(x -> {
                  data.remove(index);
                  save();
                  dialog.dismiss();
                  showHome();
                });
                dialog.getButton(-1).setOnClickListener(x -> {
                  if (date.getText().toString().trim().isEmpty() ||
                      match.getText().toString().trim().isEmpty()) {
                    Toast.makeText(this,"请填写日期和比赛",Toast.LENGTH_SHORT).show();
                    return;
                  }
                  try {
                    JSONObject g = new JSONObject();
                    g.put("p",player);
                    g.put("t",club.getSelectedItem().toString());
                    g.put("d",date.getText().toString());
                    g.put("m",match.getText().toString());
                    g.put("v",minute.getText().toString());
                    g.put("n",note.getText().toString());
                    if (index < 0) data.put(g);
                    else data.put(index,g);
                    save();
                    dialog.dismiss();
                    showHome();
                  } catch (Exception e) {
                    Toast.makeText(this,"保存失败",Toast.LENGTH_SHORT).show();
                  }
                });
              });
              dialog.show();
            }
          }
          EOF

      - name: Build APK
        run: gradle --no-daemon assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: GoalHistory-2.0-APK
          path: app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
