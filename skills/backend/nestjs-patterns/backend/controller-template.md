# NestJS Controller Template

## REST API Controller

```typescript
import {
  Controller,
  Get,
  Post,
  Put,
  Delete,
  Body,
  Param,
  Query,
  HttpCode,
  HttpStatus,
  UseGuards,
} from '@nestjs/common';
import { JwtAuthGuard } from '@/guards';
import { z } from 'zod';

// Validation schemas
const CreateDtoSchema = z.object({
  name: z.string().min(3).max(100),
  description: z.string().max(1000),
});

type CreateDto = z.infer<typeof CreateDtoSchema>;

/**
 * Controller for managing resources
 */
@Controller('api/resources')
@UseGuards(JwtAuthGuard)
export class ResourceController {
  constructor(private readonly service: ResourceService) {}

  /**
   * Get all resources
   */
  @Get()
  @HttpCode(HttpStatus.OK)
  async findAll(@Query('page') page = 1, @Query('limit') limit = 10) {
    return this.service.findAll({ page, limit });
  }

  /**
   * Get resource by ID
   */
  @Get(':id')
  @HttpCode(HttpStatus.OK)
  async findOne(@Param('id') id: string) {
    return this.service.findOne(id);
  }

  /**
   * Create new resource
   */
  @Post()
  @HttpCode(HttpStatus.CREATED)
  async create(@Body() data: unknown) {
    const validated = CreateDtoSchema.parse(data);
    return this.service.create(validated);
  }

  /**
   * Update resource
   */
  @Put(':id')
  @HttpCode(HttpStatus.OK)
  async update(@Param('id') id: string, @Body() data: unknown) {
    const validated = CreateDtoSchema.partial().parse(data);
    return this.service.update(id, validated);
  }

  /**
   * Delete resource
   */
  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  async delete(@Param('id') id: string) {
    await this.service.delete(id);
  }
}
```

## NestJS Service

```typescript
import { Injectable, NotFoundException } from '@nestjs/common';
import { createClient } from '@supabase/supabase-js';

@Injectable()
export class ResourceService {
  private readonly supabase = createClient(
    process.env.SUPABASE_URL,
    process.env.SUPABASE_SERVICE_ROLE_KEY
  );

  async findAll(options: { page: number; limit: number }) {
    const { data, error } = await this.supabase
      .from('resources')
      .select('*')
      .range(
        (options.page - 1) * options.limit,
        options.page * options.limit - 1
      );

    if (error) throw error;
    return data;
  }

  async findOne(id: string) {
    const { data, error } = await this.supabase
      .from('resources')
      .select('*')
      .eq('id', id)
      .single();

    if (error) throw new NotFoundException(`Resource ${id} not found`);
    return data;
  }

  async create(dto: CreateDto) {
    const { data, error } = await this.supabase
      .from('resources')
      .insert(dto)
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  async update(id: string, dto: Partial<CreateDto>) {
    const { data, error } = await this.supabase
      .from('resources')
      .update(dto)
      .eq('id', id)
      .select()
      .single();

    if (error) throw error;
    return data;
  }

  async delete(id: string) {
    const { error } = await this.supabase
      .from('resources')
      .delete()
      .eq('id', id);

    if (error) throw error;
  }
}
```
