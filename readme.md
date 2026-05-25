# HAPI FHIR interceptor for validation

本專案包含以下兩個主要功能的 Interceptors:

- `ValidateOpCustomizer`: 讓 HAPI FHIR 呼叫 inferno 進行驗證的 interceptor，當收到 $validate 操作時，會呼叫外部的 inferno service 進行驗證，並回傳驗證結果
- `CapabilityStatementCustomizer`: 讓 HAPI FHIR 回傳 CapabilityStatement 時，加入 TX Server 的 metadata，讓 HAPI FHIR 成為 TX Server
- `ValidateCodeOpCustomizer`: 讓 HAPI FHIR 支援 FHIR 官方 validator 傳送 $validate-code 的資料


## 如何 debugging
- 將 hapi-fhir-jpaserver-starter clone 並放到此專案內
- 更改 hapi-fhir-jpaserver-starter/pom.xml 的 parent
```xml
<parent>
    <groupId>org.cylab</groupId>
    <artifactId>cylab-hapi-fhir-jpaserver-starter</artifactId>
    <version>1.0.0</version>
</parent>
```
- 更改 hapi-fhir-jpaserver-starter/pom.xml 的 hapi.version
```xml
<properties>
    <java.version>17</java.version>
    <hapi.version>8.8.0</hapi.version>
</properties>
```
- 在 hapi-fhir-jpaserver-starter/pom.xml 的 dependencies 中加入 interceptor 的 dependency
```xml
<dependency>
    <groupId>org.cylab</groupId>
    <artifactId>cy-hapi-Interceptors</artifactId>
    <version>1.0.0</version>
</dependency>
```
- 更改所有的 `${project.parent.version}` 為 `${hapi.version}`

### 更改 hapi-fhir-jpaserver-starter 的 application.yaml

- 在 `hapi-fhir-jpaserver-starter/src/main/resources/application.yaml` 的 `custom-interceptor-classes` 中加入 interceptor 的 class

```yaml
    custom-interceptor-classes:
      - org.cylab.ValidateOpCustomizer
    #  - org.cylab.ValidateCodeOpCustomizer
    #  - org.cylab.CapabilityStatementCustomizer
```

### vscode debug 步驟

#### 步驟 1：確認環境

1. 安裝 java 17
2. 安裝 maven >= 3.8.3
3. vscode extension 安裝 Extension Pack for Java

#### 步驟 2：讓 IDE 正確匯入 Maven 專案

1. `Ctrl+Shift+P` → Java: Clean Java Language Server Workspace → Reload
2. 再執行 Java: Import Java Projects in Workspace

#### 步驟 3：IDE Debug

1. 開啟 `hapi-fhir-jpaserver-starter/src/main/java/ca/uhn/fhir/jpa/starter/Application.java`
2. 等待看到 `main` 上方出現 `Run | Debug` 按鈕，按下即可開始 Debug
