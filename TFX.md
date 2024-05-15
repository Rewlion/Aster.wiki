I implemented a simplified version of the **TFX language** presented by [Natalya Tatarchuk, Chris Tchou at GDC 2017](https://www.gdcvault.com/play/1024231/-Destiny-Shader)\
to be able to describe a whole Vulkan pipeline state in one file.\
[PDF version](https://advances.realtimerendering.com/destiny/gdc_2017/Destiny_shader_system_GDC_2017_v.4.0.pdf)

- Lexer, Parser are written with **Flex**, **Bison**
- **DXC** compiler is used as a backend to compile HLSL code into SPIR-V

TFX has two main concepts: **Scope** and **Technique**.

Scope describes a resource reservation and their bindings in the descriptor set.\
Technique is a collection of pipeline state and shader modules.

## Scope
Scope describes a resource reservation and their bindings in the descriptor set.

```
scope TAAScope
{
  reserve:
    descriptor_set(1);
    register(texture, 0-3);
    register(buffer, 0-1);

  Texture2D assetTexture = channel(assetTexture)
  sampler someSampler = extern(someSampler);
  StructuredBuffer<uint> someSRV = extern(someSRV);
  RWTexture2D<float4> uav = extern(someUAV);

  float2 cbufParam = extern(cbufParam);
  uint cbufParam2 = extern(cbufParam2);
};
```

There are two operations inside the Scope: reserve and attribute initialization.

**Reserve**: describes a descriptor set number that will be used for the scope and registers range in UAV,SRV binds.\
Every first index in buffer register implicitly goes for the Constant Buffer when there are cbuf attributes present.\
Every resource register implicitly remaps into linear vulkan api register range. Thus one should care for binding overlapping between it's type range only.

**Attribute initialization**: describes a pair [type hlslName] and [init expression]

Type - GPU resource type or CBuffer member type.
GPU resource type:
- Texture
- Buffer
- Sampler

CBuffer member type:
- float, float2, float3, float4
- int, int2, int3, int4
- uint, uint2, uint3, uint4
- float4x4

Every initialization expression will be translated to the byte code that will be executed during **Scope activation**.

Right now there are only two init expressions supported:\
**channel(cppName)** and **extern(cppName)**

Channel, Extern access a two different variables table from C++ side.\
The only difference between them is their usage pattern:
- Channel vars set automaticly during asset material processing
- Extern vars set manually from the engine code side.

It's possible in the future to support expressions like:
float foo = channel(foo2)*3.0 + channel(foo3);

Example of generated hlsl code for the Scope:
```
struct TAAScope_uniforms
{
  float2 cbufParam;
  uint2 _pod;
  uint cbufParam2;
};

ConstantBuffer<TAAScope_uniforms> TAAScope: register(b64, scope1);
sampler SomeSampler: register(s32, scope1);
StructuredBuffer<uint> someSRV: register(b65, scope1);
RWTexture2D<float4> uav: register(t0, scope1);
```

There are situations when one requies an additional hlsl code to be present before scope's code is generated\
e.g. a structure declaration before StructuredBuffer.

as a workaround Scope supports #hlsl blocks that will be placed before it's code generation.

```
scope SomeScope
{
 reserve:
   ...

#hlsl
 struct Foo {...};
#end

 StructuredBuffer<Foo> srv = extern(someSrv);
}
```

## Technique
Technique is a collection of pipeline states and HLSL code, here is a brief self explained example:

```
technique TestTechnique
{
  support scope ScopeA;
  activate scope ScopeB;

  render_state:
    polygon_mode = fill;
    cull_mode = cw;
    primitive_topology = triangle_strip;
    input:
        buffer(0):
            float2 pos: POSITION0;
        buffer(1):
            float2 uv: TEXTURE0;
            float4_u8 color: TEXTURE1;
    depth:
        test = no;
        write = no;
    blending:
        mrt(0):
            has_blending = no;
        mrt(1):
            has_blending = yes;
            src_color_blend_factor = src_alpha;
            dst_color_blend_factor = one_minus_src_alpha;
            color_blend_op = add;
            src_alpha_blend_factor = one;
            dst_alpha_blend_factor = zero;
            alpha_blend_op = add;

#hlsl
float4 vs_main(TestTechnique_input input) : SV_Position
{
  ...
}

float4 ps_main() : SV_Target
{
  ...
}
#end

compile(vs, vs_main);
compile(ps, ps_main);
}
```

Supported shader stages: VS,PS,HS,DS,CS

## C++

C++ side usage is pretty straightforward:\
set vars, activate scope, activate technique, draw|dispatch.

```
tfx::set_extern("extVar", float4x4{0});
tfx::set_channel("channelVar", uint(2));
gapi::TextureHandle tex = ...;
tfx::set_extern("someTex", tex);

gapi::CmdEncoder* encoder = ...;

tfx::activate_scope("SomeScope", encoder);
tfx::activate_technique("SomeTechnique", encoder);

encoder->updateResources();
encoder->draw(4,1,0,0);
```

During Scope activation a byte code will be executed which gathers extern,channel params from the blackboards, fills constant buffer and setups a descriptor set.\
During Technique activation a byte code will be executed to setup pipeline and run Scope's byte code (if scope activation was a part of the Technique description)
