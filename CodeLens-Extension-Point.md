Here a quick tutorial to implement your own CodeLens inside your own editor.

# Customize CodeLens 

The first step is to create your own CodeLens class to register needed data used to resolve Codelens or implement action when the CodeLens is clicked: 
 
```java
package org.eclipse.codelens.samples;

import org.eclipse.jface.dialogs.MessageDialog;
import org.eclipse.jface.text.provisional.codelens.CodeLens;
import org.eclipse.swt.widgets.Display;

public class ClassCodeLens extends CodeLens {

	private String className;
	
	public ClassCodeLens(String className, int startLineNumber) {
		super(startLineNumber);
		this.className = className;
	}

	public String getClassName() {
		return className;
	}

	@Override
	public void open() {
		Display.getDefault().asyncExec(new Runnable() {
			
			@Override
			public void run() {				
				MessageDialog.openInformation(Display.getDefault().getActiveShell(), "Open class CodeLens", ClassCodeLens.this.className);
	
			}
		});		
	}
}
```

# ICodeLensProvider  class

At this step you can implement you own CodeLens Provider like this:

```java
package org.eclipse.codelens.samples;

import java.util.ArrayList;
import java.util.List;

import org.eclipse.core.runtime.IProgressMonitor;
import org.eclipse.jface.text.IDocument;
import org.eclipse.jface.text.ITextViewer;
import org.eclipse.jface.text.provisional.codelens.AbstractSyncCodeLensProvider;
import org.eclipse.jface.text.provisional.codelens.Command;
import org.eclipse.jface.text.provisional.codelens.ICodeLens;
import org.eclipse.jface.text.provisional.codelens.ICodeLensContext;

public class ClassReferencesCodeLensProvider extends AbstractSyncCodeLensProvider {

	@Override
	public ICodeLens[] provideSyncCodeLenses(ICodeLensContext context, IProgressMonitor monitor) {
		ITextViewer textViewer = context.getViewer();
		IDocument document = textViewer.getDocument();
		List<ICodeLens> lenses = new ArrayList<>();
		int lineCount = document.getNumberOfLines();
		for (int i = 0; i < lineCount; i++) {
			String line = getLineText(document, i, false);
			int index = line.indexOf("class ");
			if (index != -1) {
				String className = line.substring(index + "class ".length(), line.length());
				index = className.indexOf(" ");
				if (index != -1) {
					className = className.substring(0, index);
				}
				if (className.length() > 0) {
					lenses.add(new ClassCodeLens(className, i + 1));
				}
			}
		}
		return lenses.toArray(new ICodeLens[0]);
	}

	@Override
	public ICodeLens resolveSyncCodeLens(ICodeLensContext context, ICodeLens codeLens, IProgressMonitor monitor) {
		ITextViewer textViewer = context.getViewer();
		IDocument document = textViewer.getDocument();
		String className = ((ClassCodeLens) codeLens).getClassName();
		int refCount = 0;
		int lineCount = document.getNumberOfLines();
		for (int i = 0; i < lineCount; i++) {
			String line = getLineText(document, i, false);
			refCount += line.contains("new " + className) ? 1 : 0;
		}
		((ClassCodeLens) codeLens).setCommand(new Command(refCount + " references", ""));
		return codeLens;
	}

	private static String getLineText(IDocument document, int line, boolean withLineDelimiter) {
		try {
			int lo = document.getLineOffset(line);
			int ll = document.getLineLength(line);
			if (!withLineDelimiter) {
				String delim = document.getLineDelimiter(line);
				ll = ll - (delim != null ? delim.length() : 0);
			}
			return document.get(lo, ll);
		} catch (Exception e) {
			e.printStackTrace();
			return null;
		}
	}

}
```

## Extension Point

You can register your custom CodeLens provider with Extension Point.

The target `mylanguage.codeLens` is used to define which Codelens provider should be executed with your editor:
 
```xml
<!-- "references" CodeLens -->
<extension
  point="org.eclipse.codelens.codeLensProviders">
   <codeLensProvider
         name="References"
         class="org.eclipse.codelens.samples.ClassReferencesCodeLensProvider"
         targetId="mylanguage.codeLens">
   </codeLensProvider>
</extension>

<!-- "implementations" CodeLens -->
<extension
  point="org.eclipse.codelens.codeLensProviders">
   <codeLensProvider
         name="Implementations"
         class="org.eclipse.codelens.samples.ClassImplementationsCodeLensProvider"
         targetId="mylanguage.codeLens">
   </codeLensProvider>
</extension>
```

#  CodeLensStrategy

Create an instance of CodeLensStrategy bound with the text viewer of your editor and target .

```java
ITextViewer textViewer = ...
CodeLensStrategy codelens = new CodeLensStrategy(new DefaultCodeLensContext(textViewer), false);		
codelensStategy.addTarget("mylanguage.codeLens");
```

When editor changed, codelens strategy should be updated. In a Thread background or other thing update codelensStategy when your editor changed:

```java
codelensStategy.reconcile(null, null);
```