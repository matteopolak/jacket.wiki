# MojoShader

> **API reference:** [MojoShader on the docs site](https://jacket.matteopolak.com/api/MojoShader) has every declaration with its signature, examples and source link.

Bindings to MojoShader, a library that translates Direct3D shaders for other graphics APIs.

`MOJOSHADER_parse` converts compiled shader bytecode and `MOJOSHADER_compile` compiles HLSL source, both
for an output profile named by a string.

## Import

```jai
#import "MojoShader";
```

## Types

| Name | Summary |
| --- | --- |
| `MOJOSHADER_astBlockStatement` | something enclosed in "{}" braces. |
| `MOJOSHADER_astData` | Structure used to return data from parsing of a shader into an AST... |
| `MOJOSHADER_astDataTypeStructMember` | This is just part of DataTypeStruct, never appears outside of it. |
| `MOJOSHADER_astDataTypeType` | High-level datatypes for AST nodes. |
| `MOJOSHADER_astExpressionIdentifier` | Identifier indexes aren't available until semantic analysis phase completes. |
| `MOJOSHADER_astGeneric` | You can cast any AST node pointer to this. |
| `MOJOSHADER_astNode` | this is way cleaner than all the nasty typecasting. |
| `MOJOSHADER_astNodeType` | Structures that make up the parse tree... |
| `MOJOSHADER_attribute` | These are the attributes to be set for a shader. "Attributes" are what Direct3D calls "Vertex Declarations Usages" ... |
| `MOJOSHADER_attributeType` | Data types for vertex attribute streams. |
| `MOJOSHADER_compileData` | Structure used to return data from parsing of a shader... |
| `MOJOSHADER_constant` | These are the constants defined in a shader. |
| `MOJOSHADER_glGetProcAddress` | Signature for function lookup callbacks. |
| `MOJOSHADER_includeClose` | This callback allows an app to clean up the results of a previous includeOpen callback. |
| `MOJOSHADER_includeOpen` | This callback allows an app to handle #include statements for the preprocessor. |
| `MOJOSHADER_includeType` | Used with the MOJOSHADER_includeOpen callback. |
| `MOJOSHADER_irBinOpType` | These are used for MOJOSHADER_irBinOp |
| `MOJOSHADER_irDiscard` | You can cast any IR node pointer to this. |
| `MOJOSHADER_irExpression` | Wrap the whole category in a union for type "safety." |
| `MOJOSHADER_irExprInfo` | MOJOSHADER_irExpression types... |
| `MOJOSHADER_irExprList` | MOJOSHADER_irMisc types. |
| `MOJOSHADER_irGeneric` | You can cast any IR node pointer to this. |
| `MOJOSHADER_irMisc` | Wrap the whole category in a union for type "safety." |
| `MOJOSHADER_irMove` | MOJOSHADER_irStatement types. |
| `MOJOSHADER_irNode` | This is a catchall for all your needs. :) |
| `MOJOSHADER_irNodeType` | Intermediate Representation interface... !!! |
| `MOJOSHADER_irStatement` | Wrap the whole category in a union for type "safety." |
| `MOJOSHADER_malloc` | These allocators work just like the C runtime's malloc() and free() (in fact, they probably use malloc() and free() internally if you don't specify your own allocator, but don't rely on that... |
| `MOJOSHADER_parseData` | Structure used to return data from parsing of a shader... |
| `MOJOSHADER_preprocessData` | Structure used to return data from preprocessing of a shader... |
| `MOJOSHADER_preprocessorDefine` | Structure used to pass predefined macros. |
| `MOJOSHADER_preshaderOpcode` | !!! |
| `MOJOSHADER_sampler` | These are the samplers to be set for a shader. ... |
| `MOJOSHADER_samplerMap` | This struct is used if you have to force a sampler to a specific type. |
| `MOJOSHADER_samplerType` | Data types for samplers. |
| `MOJOSHADER_shaderType` | These are enum values, but they also can be used in bitmasks, so we can test if an opcode is acceptable: if (op->shader_types & ourtype) {} ... |
| `MOJOSHADER_swizzle` | Use this if you want to specify newly-parsed code to swizzle incoming data. |
| `MOJOSHADER_symbolRegisterSet` | MOJOSHADER_symbol data. |
| `MOJOSHADER_uniform` | These are the uniforms to be set for a shader. "Uniforms" are what Direct3D calls "Constants" ... |
| `MOJOSHADER_uniformType` | Data types for uniforms. |
| `MOJOSHADER_usage` | Data types for attributes. |
| `MOJOSHADER_vertexElementFormat` | SPIR-V interface... |

## Constants

| Name | Summary |
| --- | --- |
| `MOJOSHADER_POSITION_NONE` | These are used with MOJOSHADER_error as special case positions. |
| `MOJOSHADER_PROFILE_ARB1` | Profile string for OpenGL ARB 1.0 shaders: GL_ARB_(vertex\|fragment)_program. |
| `MOJOSHADER_PROFILE_BYTECODE` | Profile string for passthrough of the original bytecode, unchanged. |
| `MOJOSHADER_PROFILE_D3D` | Profile string for Direct3D assembly language output. |
| `MOJOSHADER_PROFILE_GLSL` | Profile string for GLSL: OpenGL high-level shader language output. |
| `MOJOSHADER_PROFILE_GLSL120` | Profile string for GLSL 1.20: minor improvements to base GLSL spec. |
| `MOJOSHADER_PROFILE_GLSLES` | Profile string for GLSL ES: minor changes to GLSL output for ES compliance. |
| `MOJOSHADER_PROFILE_GLSLES3` | Profile string for GLSL ES: changes to GLSL output for ES 3.x compliance. |
| `MOJOSHADER_PROFILE_GLSPIRV` | Profile string for ARB_gl_spirv-friendly SPIR-V binary output |
| `MOJOSHADER_PROFILE_HLSL` | Profile string for HLSL Shader Model 4 output. |
| `MOJOSHADER_PROFILE_METAL` | Profile string for Metal: Apple's lowlevel API's high-level shader language. |
| `MOJOSHADER_PROFILE_NV2` | Profile string for OpenGL ARB 1.0 shaders with Nvidia 2.0 extensions: GL_NV_vertex_program2_option and GL_NV_fragment_program2 |
| `MOJOSHADER_PROFILE_NV3` | Profile string for OpenGL ARB 1.0 shaders with Nvidia 3.0 extensions: GL_NV_vertex_program3 and GL_NV_fragment_program2 |
| `MOJOSHADER_PROFILE_NV4` | Profile string for OpenGL ARB 1.0 shaders with Nvidia 4.0 extensions: GL_NV_gpu_program4 |
| `MOJOSHADER_PROFILE_SPIRV` | Profile string for SPIR-V binary output |
| `MOJOSHADER_SRC_PROFILE_HLSL_VS_1_1` | Source profile strings for HLSL: Direct3D High Level Shading Language. |

## Procedures

| Name | Summary |
| --- | --- |
| `MOJOSHADER_assemble` | This function is optional. |
| `MOJOSHADER_changeset` | For determining the revision control changeset of MojoShader you are using: const char *compiled_against = MOJOSHADER_CHANGESET; const char *linked_against = MOJOSHADER_changeset(); |
| `MOJOSHADER_compile` | This function is optional. |
| `MOJOSHADER_d3d11BindShaders` | This binds individual shaders together, to be linked into a single working program once MOJOSHADER_d3d11ProgramReady is called. |
| `MOJOSHADER_d3d11CompileShader` | Compile a buffer of Direct3D 9 shader bytecode into a Direct3D 11 shader. |
| `MOJOSHADER_d3d11CompileVertexShader` | Using the given input layout, compiles the vertex shader with input parameters that will be compatible with the incoming vertex data. |
| `MOJOSHADER_d3d11CreateContext` | Prepare MojoShader to manage Direct3D 11 shaders. |
| `MOJOSHADER_d3d11DeleteShader` | Free the resources of a compiled shader. |
| `MOJOSHADER_d3d11DestroyContext` | Deinitialize MojoShader's D3D11 shader management. |
| `MOJOSHADER_d3d11GetBoundShaders` | This queries for the shaders currently bound to the active context. |
| `MOJOSHADER_d3d11GetError` | Get any error state we might have picked up, such as failed shader compilation. |
| `MOJOSHADER_d3d11GetShaderParseData` | Get the MOJOSHADER_parseData structure that was produced from the call to MOJOSHADER_d3d11CompileShader(). |
| `MOJOSHADER_d3d11GetVertexAttribLocation` | Return the location of a vertex attribute for the given vertex shader. |
| `MOJOSHADER_d3d11MapUniformBufferMemory` | Fills register pointers with pointers that are directly used to push uniform data to the D3D11 shader context. |
| `MOJOSHADER_d3d11ProgramReady` | Inform MojoShader that it should commit any pending state and prepare the final shader program object, linking the input/output parameter data to be compatible with the more-strict Shader Model 4... |
| `MOJOSHADER_d3d11ShaderAddRef` | Increments a shader's internal refcount. |
| `MOJOSHADER_d3d11UnmapUniformBufferMemory` | Tells the context that you are done with the memory mapped by MOJOSHADER_d3d11MapUniformBufferMemory(). |
| `MOJOSHADER_freeAstData` | Call this to dispose of AST parsing results when you are done with them. |
| `MOJOSHADER_freeCompileData` | Call this to dispose of compile results when you are done with them. |
| `MOJOSHADER_freeParseData` | Call this to dispose of parsing results when you are done with them. |
| `MOJOSHADER_freePreprocessData` | Call this to dispose of preprocessing results when you are done with them. |
| `MOJOSHADER_freePreshader` | You almost certainly don't need this function, unless you absolutely know why you need it without hesitation. |
| `MOJOSHADER_glAvailableProfiles` | Get a list of available profiles. |
| `MOJOSHADER_glBestProfile` | Determine the best profile to use for the current system. |
| `MOJOSHADER_glBindProgram` | This binds the program (using, for example, glUseProgramObjectARB()), and disables all the client-side arrays so we can reset them with new values if appropriate. |
| `MOJOSHADER_glBindShaders` | This binds individual shaders as if you had linked them with MOJOSHADER_glLinkProgram(), and used MOJOSHADER_glBindProgram() on the linked result. |
| `MOJOSHADER_glCompileShader` | Compile a buffer of Direct3D shader bytecode into an OpenGL shader. |
| `MOJOSHADER_glCreateContext` | Prepare MojoShader to manage OpenGL shaders. |
| `MOJOSHADER_glDeleteProgram` | Free the resources of a linked program. |
| `MOJOSHADER_glDeleteShader` | Free the resources of a compiled shader. |
| `MOJOSHADER_glDestroyContext` | Deinitialize MojoShader's OpenGL shader management. |
| `MOJOSHADER_glGetBoundShaders` | This queries for the shaders currently bound to the active context. |
| `MOJOSHADER_glGetError` | Get any error state we might have picked up. |
| `MOJOSHADER_glGetPixelShaderUniformB` | The equivalent of MOJOSHADER_glGetVertexShaderUniformB() for pixel shaders. |
| `MOJOSHADER_glGetPixelShaderUniformF` | The equivalent of MOJOSHADER_glGetVertexShaderUniformF() for pixel shaders. |
| `MOJOSHADER_glGetPixelShaderUniformI` | The equivalent of MOJOSHADER_glGetVertexShaderUniformI() for pixel shaders. |
| `MOJOSHADER_glGetShaderParseData` | Get the MOJOSHADER_parseData structure that was produced from the call to MOJOSHADER_glCompileShader(). |
| `MOJOSHADER_glGetVertexAttribLocation` | Return the location of a vertex attribute for the currently-bound program. |
| `MOJOSHADER_glGetVertexShaderUniformB` | Retrieve a boolean uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glGetVertexShaderUniformF` | Retrieve a floating-point uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glGetVertexShaderUniformI` | Retrieve an integer uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glLinkProgram` | Link a vertex and pixel shader into an OpenGL program. |
| `MOJOSHADER_glMakeContextCurrent` | You must call this before using the context that you got from MOJOSHADER_glCreateContext(), and must use it when you switch to a new GL context. |
| `MOJOSHADER_glMapUniformBufferMemory` | Fills register pointers with pointers that are directly used to push uniform data to the GL shader context. |
| `MOJOSHADER_glMaxUniforms` | Get the maximum uniforms a shader can support for the current GL context, MojoShader profile, and shader type. |
| `MOJOSHADER_glProgramReady` | Inform MojoShader that it should commit any pending state to the GL. |
| `MOJOSHADER_glProgramViewportInfo` | Provide information about the current viewport to the prepared shader program. |
| `MOJOSHADER_glSetLegacyBumpMapEnv` | Set up the vector for the TEXBEM opcode. |
| `MOJOSHADER_glSetPixelShaderUniformB` | The equivalent of MOJOSHADER_glSetVertexShaderUniformB() for pixel shaders. |
| `MOJOSHADER_glSetPixelShaderUniformF` | The equivalent of MOJOSHADER_glSetVertexShaderUniformF() for pixel shaders. |
| `MOJOSHADER_glSetPixelShaderUniformI` | The equivalent of MOJOSHADER_glSetVertexShaderUniformI() for pixel shaders. |
| `MOJOSHADER_glSetVertexAttribDivisor` | Modify the rate at which this vertex attribute advances during instanced rendering. |
| `MOJOSHADER_glSetVertexAttribute` | Connect a client-side array to the currently-bound program. |
| `MOJOSHADER_glSetVertexShaderUniformB` | Set a boolean uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glSetVertexShaderUniformF` | Set a floating-point uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glSetVertexShaderUniformI` | Set an integer uniform value (what Direct3D calls a "constant"). |
| `MOJOSHADER_glShaderAddRef` | Increments a shader's internal refcount. |
| `MOJOSHADER_glUnmapUniformBufferMemory` | Tells the context that you are done with the memory mapped by MOJOSHADER_glMapUniformBufferMemory(). |
| `MOJOSHADER_linkSPIRVShaders` | You almost certainly don't need this function, unless you absolutely know why you need it without hesitation. |
| `MOJOSHADER_maxShaderModel` | Determine the highest supported Shader Model for a profile. |
| `MOJOSHADER_parse` | Parse a compiled Direct3D shader's bytecode. |
| `MOJOSHADER_parseAst` | You almost certainly don't need this function, unless you absolutely know why you need it without hesitation. |
| `MOJOSHADER_parsePreshader` | You almost certainly don't need this function, unless you absolutely know why you need it without hesitation. |
| `MOJOSHADER_preprocess` | This function is optional. |
| `MOJOSHADER_sdlBindProgram` | This binds the program to the active context, and does nothing particularly special until you start working with uniform buffers or shader modules. |
| `MOJOSHADER_sdlBindShaders` | This "binds" individual shaders, which effectively means the context will store these shaders for later retrieval. |
| `MOJOSHADER_sdlCompileShader` | Compile a buffer of Direct3D shader bytecode into an SDL_gpu shader module. |
| `MOJOSHADER_sdlCreateContext` | Prepares a context to manage SDL_gpu shaders. |
| `MOJOSHADER_sdlDeleteProgram` | Free the resources of a linked program. |
| `MOJOSHADER_sdlDeleteShader` | Decrements a shader's internal refcount, and deletes if the refcount is zero. |
| `MOJOSHADER_sdlDestroyContext` | Deinitialize MojoShader's SDL_gpu shader management. |
| `MOJOSHADER_sdlGetBoundShaderData` | This queries for the shaders currently bound to the active context. |
| `MOJOSHADER_sdlGetError` | Get any error state we might have picked up. |
| `MOJOSHADER_sdlGetSamplerSlots` | Gets the number of sampler slots needed by a given shader module. |
| `MOJOSHADER_sdlGetShaderFormats` | Call this function to get the 'formatFlags' parameter for SDL_CreateGPUDevice. |
| `MOJOSHADER_sdlGetShaderParseData` | Get the MOJOSHADER_parseData structure that was produced from the call to MOJOSHADER_sdlCompileShader(). |
| `MOJOSHADER_sdlGetShaders` | Get the SDL_GPUShaderModules from the currently bound shader program. |
| `MOJOSHADER_sdlGetUniformBufferSize` | Returns the minimum required size of the uniform buffer for this shader. |
| `MOJOSHADER_sdlGetVertexAttribLocation` | Return the location of a vertex attribute for the given shader. |
| `MOJOSHADER_sdlLinkProgram` | Link bound vertex and pixel shader into a working SDL_gpu shader program. |
| `MOJOSHADER_sdlMapUniformBufferMemory` | Fills register pointers with pointers that are directly used to push uniform data to the SDL3 shader context. |
| `MOJOSHADER_sdlShaderAddRef` | Increments a shader's internal refcount. |
| `MOJOSHADER_sdlUnmapUniformBufferMemory` | Tells the context that you are done with the memory mapped by MOJOSHADER_sdlMapUniformBufferMemory(). |
| `MOJOSHADER_sdlUpdateUniformBuffers` | Pushes the uniform buffer updates for the currently bound program. |
| `MOJOSHADER_version` | For determining the version of MojoShader you are using: const int compiled_against = MOJOSHADER_VERSION; const int linked_against = MOJOSHADER_version(); |

The docs site also lists 112 declarations that have no description.

---

Generated from [`stdlib/MojoShader/module.jai`](https://github.com/matteopolak/jacket/blob/main/stdlib/MojoShader/module.jai) and its doc comments. Fix the source, not this page.
