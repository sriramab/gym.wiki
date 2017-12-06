```java
package addition_srirama;

import msi.gama.metamodel.agent.IAgent;
import msi.gama.precompiler.ITypeProvider;
import msi.gama.metamodel.shape.IShape;
import msi.gama.precompiler.GamlAnnotations.doc;
import msi.gama.precompiler.GamlAnnotations.operator;
import msi.gama.runtime.IScope;
import msi.gama.util.IList;
import msi.gaml.operators.*;

public class InsideGeomList {

	@operator(value="inside_any_of", type = ITypeProvider.SECOND_CONTENT_TYPE)
	@doc(value="This operators evaluates if the calling agent is inside any of the other agent shapes")
	public static IAgent inside_any_of(final IScope scope, final IAgent one, final IList<IAgent> poly){
	//public static IAgent inside_any_of(final IScope scope, final IAgent one, final IList<IAgent> poly){
		//IAgent s = scope.getAgent();
		//IAgent sendback = null;
		for (IAgent E : poly) {
	        if (Spatial.Properties.covers(E.getGeometry(),one.getGeometry()))
	        {
	        	return  E;
	        }
	    }
		return null;
	}
	
	
}

```